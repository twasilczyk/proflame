# Proflame protocol notes

Status: **solved**. Framing and checksums verified 2026-08-16; the command
fields confirmed by controlled captures 2026-08-17.

The frame format below was derived from scratch from two captures of the
fireplace remote taken beside the fireplace at 315 MHz, and independently
reproduces the checksum relation that had been derived earlier from an
community packet table from [rtl_433#1905][rtl-433-1905]. Test data lives in `tests/`, and
`tools/decode_proflame.py` is the reference decoder.

## Physical layer

| property | value |
|----------|-------|
| carrier | `315.000 MHz`, OOK |
| nominal receive symbol | 450 µs |
| coding | Manchester, `10` = 1, `01` = 0 |
| frame | 7 blocks × 26 symbols |
| repeats | frame repeated while the button is held, ~4.15 ms between frames |

315 MHz is the FCC variant; SIT also ships a 433.92 MHz CE variant, so the band
is regional rather than fixed.

Earlier demodulated captures cluster at 400/850/1300 µs for marks and
500/950 µs for spaces. Slicing threshold affects these apparent widths;
quantizing to the decoder's nominal 450 µs recovers the symbol structure.
That nominal value does not specify the RF-envelope duration of each run.

### Transmit timing correction

SDR measurements at 50% RF-envelope amplitude crossings show
CC1101 closely reproducing the requested multiples of 450 µs, while ON and
OFF captures from two original remotes show shorter marks and longer spaces.
The remote payloads differ, so the comparison is by equivalent run length,
not by aligning entire waveforms as if their data were identical.

The encoder uses `mark(n) = n*T - bias` and `space(n) = n*T + bias`, with
`T = 447 µs` (`TX_SYMBOL_US`) and `bias = 27 µs` (`TX_EDGE_BIAS_US`). An
equal-weight least-squares fit to the five remote range midpoints below gives
about 447.13 µs and 27.18 µs, rounded to whole microseconds. These are approximate
transmit parameters based on measurements, not exact protocol specifications.
The decoder retains `SYMBOL_US = 450`.

| interval | CC1101 before correction | original remotes | corrected request | residual vs remote midpoint |
|----------|---------------------------|------------------|-------------------|-----------------------------|
| 1-symbol mark | ~450 µs | ~420–423 µs | 420 µs | −1.5 µs |
| 2-symbol mark | ~901 µs | ~867–869 µs | 867 µs | −1 µs |
| 3-symbol mark / sync | ~1351 µs | ~1311–1314 µs | 1314 µs | +1.5 µs |
| 1-symbol space | ~450 µs | ~472–476 µs | 474 µs | 0 µs |
| 2-symbol space | ~901 µs | ~920–925 µs | 921 µs | −1.5 µs |

All five requested durations fall within the reported ranges. In particular,
the 1314 µs sync is at the upper end of its range: 0–3 µs longer than the
measured values. The simple shared model leaves these small residuals rather
than fitting each run length separately.

The bias is applied once per contiguous run, after merging equal Manchester
symbols. Signed raw timings are positive for marks and negative for spaces,
so ordinary returned space durations are −474 and −921 µs. The Manchester symbols,
blocks, payload bytes, parity, and checksums are unchanged. The API still
omits the final space, which belongs to the following silence. Carrier
frequency, repetition count, and inter-frame gap are unchanged.

The corrected output still needs an RF recapture and a fireplace reliability
test. The observed timing mismatch is not a proven cause of unreliable operation.

### Experimental inter-byte spacing

With the pulse correction above and CC1101 `symbol_rate=50000`, subsequent
SDR captures show accurate, consistent ordinary pulses. CC1101's inter-byte
spaces measure approximately 474 µs; the original remote's six boundary
spaces average approximately 530, 497, 500, 519, 507, and 517 µs, respectively.
The CC1101 seven-byte frame finishes approximately 288 µs earlier.

`TX_INTER_BYTE_EXTRA_US = 40` experimentally extends the existing trailing
RF-off space of each byte except the last. Runs are merged while each byte's
boundary is still known, then that boundary's space receives one extension,
independently of the mark/space bias. The six boundary spaces become 514 µs
(−514 in signed timings), adding exactly 240 µs per frame. This leaves about
48 µs of the measured frame-duration difference; 40 µs is an approximation,
not a confirmed protocol constant.

Setting this constant to zero restores the pulse-corrected waveform without
the extensions. Ordinary pulses, encoded symbols and bytes, parity/checksums,
final-space omission, repeat count, and the gap between repeated frames are
unchanged. This library change does not alter ESPHome radio settings or receive
decoding. RF recapture and an actual fireplace test are still needed to assess
the extension's effect on the transmitted signal and reliability.

## Block format

Each block is 26 symbols:

    3 symbols mark + 1 symbol space     sync; three consecutive equal symbols
                                        cannot occur in Manchester, so this is
                                        a deliberate code violation
    8 data bits, Manchester, MSB first
    1 start-of-frame flag               set in block 0 only
    1 parity bit                        even parity over the preceding 9 bits
    1 stop bit                          always 1

Verified across 29 frames: parity, stop bit and start-of-frame flag hold in
every block of every cleanly received frame.

## Frame fields

The seven blocks are, in order:

    serial1  serial2  version  cmd1  cmd2  checksum1  checksum2

For the remote in this house: `serial1 = 0x00`, `serial2 = 0x86`,
`version = 0x02`.

That is worth pausing on. The earlier prototype's notes recorded a "Remote ID" of
`008602` with no explanation of its structure; decoding the air interface from
scratch produced exactly those three bytes as three separate fields. The two
independent derivations agree.

## Checksums

Each half is covered independently, `checksum1` by `cmd1` and `checksum2` by
`cmd2`, with the same function and a per-remote constant:

    cs = M(cmd) ^ K
    M(byte)   = (byte & 0xF0) ^ nibble(byte & 0x0F) ^ nibble(byte >> 4)
    nibble(n) = (n ^ (n << 5)) & 0xFF

For this remote, **K = 0x0a for half 1 and 0x86 for half 2**, constant across
all 29 captured frames spanning six distinct command values.

This model came from `tests/cmd.csv`, a table of 220 packets from five other
remotes in the community table ([rtl_433#1905][rtl-433-1905]), where it reproduced 440 of 440
checksum bytes. It then predicted ours correctly on the first try. Deriving `K`
needs only one valid frame, so no part of the serial-to-`K` mapping has to be
solved to transmit.

## Command semantics

The full bit layout, from [smartfire][smartfire] and checked against every
capture we have:

    cmd1:  pilot(1)  light(3)  reserved(2)  thermostat(1)  power(1)
    cmd2:  front(1)  fan(3)    aux(1)       flame(3)

| field | meaning | confidence |
|-------|---------|------------|
| `cmd1` bit 0 | **Power.** `1` is on, `0` is off. | Confirmed by a controlled capture |
| `cmd1` bit 1 | **Thermostat ("smart") mode.** `1` is smart, `0` is manual. | Confirmed by a controlled capture |
| `cmd1` bits 3–2 | Reserved; zero in every frame seen. | — |
| `cmd1` bits 6–4 | **Accent light, 0–6.** | Confirmed by a controlled sweep |
| `cmd1` bit 7 | **Continuous pilot.** `1` is CPI, `0` is IPI. | Confirmed by a controlled toggle |
| `cmd2` bits 2–0 | **Main flame level, 0–6.** | Confirmed |
| `cmd2` bit 3 | The auxiliary outlet. | smartfire's claim; this handset has no separate control for it |
| `cmd2` bits 6–4 | **Blower, 0–6.** Reaches 0, so it can be switched off. | Confirmed by a controlled sweep |
| `cmd2` bit 7 | Front flame / split. | smartfire's claim; **this appliance does not have the feature** |

**All sixteen bits are now accounted for by direct observation**, bar the two
this appliance cannot exercise. Six fields were confirmed by controlled
captures on our own remote; split flame does not exist on this unit and the
handset has no separate aux control, so those two rest on smartfire alone; and
the two reserved bits have never been set in any frame we have received.
`docs/MAPPING.md` is the procedure that got there.

Three independent things agree on this layout, which is why the field
*boundaries* are treated as settled even where the *labels* are not:

1. smartfire derived it from its own remote.
2. It explains every press we captured, with nothing left over: power moved
   only `power`, the flame buttons only `flame`, switching to smart mode only
   `thermostat`.
3. The community `cmd.csv` obeys it. Across 220 packets from five other
   remotes, every nibble that would encode a 3-bit level of 7 is **absent** —
   `0x7` and `0xf` never appear as `cmd1`'s high nibble, nor as either of
   `cmd2`'s — and `cmd1`'s low nibble never exceeds 3. That is exactly the
   constraint "three-bit fields count 0 to 6, and the reserved bits are never
   set", holding across a table of other people's remotes, recorded years
   before this project existed. It
   also retroactively explains the shape those notes recorded without
   explanation: "high nibbles 0–6 with an optional 0x8 flag" is `light` with
   `pilot` above it.

What that does *not* settle is which three-bit field is which. `cmd2`'s upper
field could be the blower or something else entirely; only pressing the button
says. That is what `docs/MAPPING.md` is for.

The on/off bit was isolated on 2026-08-16 by a capture of the power button
pressed on, off, on, off with nothing else touched
(`tests/frames/power_on_off.timings.json`, 25 of 25 frames clean). Exactly one
field moved: `cmd1` alternated `0x01 → 0x00 → 0x01 → 0x00`.

`cmd2` stayed at `0x36` across both states, which says something useful: **off
is not "flame level zero"**. The level rides along unchanged and the appliance
resumes at it, exactly as the physical remote behaves. The corollary is that
turning the fireplace off at some *other* flame level would be a frame no
remote has sent, and the project does not synthesize those.

The community `cmd.csv` does not corroborate any of this, and should not be
read as if it did: it is a systematic sweep of command values, not a log of
presses with known meaning. Semantics come only from captures where the button
is known.

### Five fields confirmed on our own remote (2026-08-17)

`tests/frames/manual_sweeps.frames.jsonl` is a 73-minute session recorded by
the daemon: the handset was switched from smart to manual mode, and then the
blower, the accent light and the flame were each swept from off up to high and
back down.

Across the whole session there is **exactly one** transition that moves more
than one field, and it is the deliberate mode switch. Every other step moves a
single field. Three sweeps landing in three different places is a much stronger
result than any one of them: a layout that merely fit the earlier data would
not survive that.

So `power`, `flame`, `thermostat`, `fan`, `light` and `pilot` are confirmed on
this remote. `aux` and `front` are unreachable rather than unverified — this
appliance has no split flame, and the handset's MODE cycle is Flame / Blower /
"Lights (AUX)", with no separate aux control — so they rest on smartfire's word
and cannot be settled here. The two reserved bits have been zero in every frame
ever received.

Cycling the pilot between intermittent (IPI) and continuous (CPI) later in the
same session moved `pilot` and nothing else, four times over, which was the
last field this hardware could test.

Two open questions closed along the way. **The blower reaches 0**, so it can be
switched off over RF rather than only turned down. And `fan` reading 3 in every
earlier capture was simply the blower sitting at level 3 — the field was right
all along.

One more detail worth keeping, because it will matter for Home Assistant: the
final power-off moved **only** the `power` bit, leaving flame, fan and light
where they were. Combined with the earlier capture, where switching off left
`cmd2 = 0x36` untouched, the appliance clearly remembers its levels across a
power cycle rather than zeroing them.

Reception over the session: 236 of 266 frames decoded. The shortfall is not
weak signal — all but eleven frames arrived saturated — but fragmentary bursts,
with edge counts running down to 15 where a whole frame is 131 to 143. The
signal dropped mid-frame. It cost nothing: five identical frames carry each
state, and every step of every sweep survived. Frame loss is not information
loss here.

Holding a button does step faster than five frames per level, though. Some
levels appear only once or twice in the recording, and a few are skipped
entirely, so a receiver must not assume it sees every intermediate state.

### The appliance is stateless; the handset holds the state

This is the protocol's most consequential property, and it shapes any
consumer's design.

Every frame carries the complete state of every field — never a delta, never an
increment. The handset repeats that whole state five times per press. Switching
off leaves the flame, blower and light levels intact in the frame, and turning
back on restores them. Nothing in the protocol ever asks the appliance what it
is currently doing.

The reading that fits all of it: **the appliance simply obeys the last complete
state it was told, and the handset is the thing that remembers.** The levels
that "survive" a power cycle survive in the handset, not in the fireplace.

The handset's own label supports this from the other side. It offers three
thermostat choices — SMART ("fire modulates up/down and on/off"), ON ("standard
thermostat — fire will turn on/off") and OFF ("thermostat is off — manual
operation") — but the protocol has only **one** thermostat bit, and across 314
frames covering all of this the two spare bits of `cmd1` were never once set.
So the difference between "modulates the flame" and "only switches on and off"
is not transmitted at all. It is behavior inside the handset, which decides
what complete state to send and when.

We watched it do exactly that: in smart mode the handset drives `power` as well
as `flame`, unprompted, and `cmd1 = 0x02` — thermostat set, power clear — is the
state where it had decided the room was warm enough.

#### What this costs the integration

**Two state holders that cannot hear each other.** Home Assistant will hold a
model and transmit from it; the handset holds its own and cannot receive. After
Home Assistant changes anything, the handset's model is stale, and the next
press on it will transmit that stale state and silently undo the change.

Listening (M5) fixes one direction only. Home Assistant can track every frame it
hears, including the handset's, so its model stays right. The handset has no
such option — it is a transmitter.

There is no protocol-level fix for this; it is a property of the appliance. What
an integration can do is make the failure legible rather than surprising: treat
the handset as authoritative whenever it speaks, and expect a press after a
Home Assistant command to revert things.

### Thermostat mode

`tests/frames/smart_mode.frames.jsonl` was recorded by the daemon on
2026-08-17 with the appliance in thermostat mode, and it is the first capture
containing `cmd1 = 0x03`. Bit 0 is set (on, which matches), and bit 1 is set,
which no earlier capture ever showed.

On its own that was suggestive rather than proof: several things changed
between the last known state and this capture — the appliance was turned on,
the flame adjusted, and the mode changed — so bit 1 was only *correlated* with
thermostat mode. The independent layout naming that same bit `thermostat` is
what settles it. A capture toggling only the mode would still be worth having,
and is step 2 of `docs/MAPPING.md`.

Worth having anyway: the checksum model predicted `cmd1 = 0x03`'s checksum
correctly, a command byte that appears in no earlier capture and in no row of
`cmd.csv` for this remote. That is independent evidence the model generalizes
rather than merely fitting the data it came from.

**In thermostat mode the remote transmits on its own.** These ten frames
arrived with nobody touching it: the handset holds the temperature sensor, and
it stepped the flame from `0x31` to `0x30` three seconds apart to regulate.
Two consequences. It is a free source of live frames for testing. And it is a
hazard for M5 — received frames are not all user intent, so a naive state sync
would treat the thermostat's own regulation as a command and fight it.

Each level was transmitted as five identical frames before the next step, so
the remote emits the whole state repeatedly rather than sending an increment.

Mapping the rest needs controlled captures: press one button, note what
changed. Fan, accent light and aux are unmapped, and thermostat mode has only
the correlation above.

The daemon makes that easier than the bench tools did — `hrf serve --record
frames.jsonl` keeps every frame it hears, across restarts and disconnects, and
`tools/decode_proflame.py` reads the file directly.

## Reproducing

    hrf demod --in flame_up.cs8 --gap-us 3000 --threshold 0.3 --out-all up.json
    uv run python tools/decode_proflame.py up.json

Signal processing (`hrf demod`) lives in the hackrf-proxy repository; the
protocol lives here. The `proflame` library is the authoritative
implementation — its golden tests freeze this document's numbers in place —
and `tools/decode_proflame.py` is the independent decoder with the framing
diagnostics the library's all-or-nothing decoder deliberately omits. Both
were validated frame for frame against the original Rust implementation
before it was retired.

`--gap-us 3000` matters: the default 10 ms is longer than the 4.15 ms
inter-frame gap, so frames get merged into one 429 ms blob and the histogram
smears. `tests/frames/*.timings.json` are the demodulated captures, kept as
regression data since the raw IQ is 20 MB per capture.

## Transmission is accepted (2026-08-16)

Replaying a captured frame verbatim — `cmd1 = 0x01`, `cmd2 = 0x32`, ten
repetitions 4.15 ms apart, 315 MHz, TX VGA 30 dB with the amplifier off —
**ignited the fireplace from the cold state**. Receiving and transmitting
are both proven end to end, which closes M1.

Nothing was synthesized for that test. The frame was a byte-for-byte reproduction
of one the remote itself had sent minutes earlier, which is what made it safe to
send before the command semantics were mapped.

## Safety: the asymmetry is resolved (2026-08-16)

The project ran for a while able to ignite the fireplace but not extinguish it,
because every frame captured encoded *on* and the off bit was unknown. The
power capture closes that: a verbatim off frame is now on file, so both
directions are reachable by replaying frames the remote itself has sent.

The rule that made this safe still stands and still binds. **Replaying a
captured frame is safe** — it can only reproduce a state the remote just asked
for. **Synthesizing a frame that has never been observed means guessing bits on
a gas appliance**, and is not something to settle by experiment. That
distinction is why the off bit was worth waiting for a capture rather than
inferring from `cmd.csv`.

Thermostat mode still deserves particular care whenever it is mapped, since it
makes the appliance cycle on its own and will fight Home Assistant.

## The echo: unresolved, and our test cannot settle it

smartfire reports that the fireplace echoes a successful command back verbatim.
Whether ours does is **still open**, and the reason is worth writing down
because it is a limit of the equipment rather than of the effort.

Transmitting and then listening finds nothing, twice — once with a full
eleven-frame command and once cut to three frames, so the radio's own deaf
window was only 253 ms. That looks like an answer, and it is not one: a single
half-duplex radio cannot hear anything during its own transmission, which is
exactly when a reply would arrive.

There is also evidence pointing the *other* way. When the handset is pressed,
the receiver is fully awake, and yet a good fraction of those frames come back
malformed in a very particular manner: bursts longer than one frame, decoding
correctly through the serial and version blocks and then turning to noise —
"8 blocks, expected 7". Two transmitters overlapping on one frequency produce
exactly that. It is also what a merged inter-frame gap produces, so it is
suggestive rather than conclusive.

**Settling it needs a second receiver** — one that is not the transmitter, and
so is never deaf. A CC1101 listening alongside would hear the whole exchange:
our command, any reply, and the timing between them. That is the test to run,
and until it is run neither answer is established.

What does *not* depend on the outcome: the appliance beeps when it accepts a
command, so a transmission that works is confirmable by ear, and every command
Home Assistant sends is a command it cannot verify in software either way.

## Still open

1. `aux` and `front`, which this appliance and handset cannot exercise. They
   would need different hardware, and nothing here depends on them.
3. The serial-to-`K` derivation, which is not needed for our own remote and may
   not be worth solving.

## Reference

- [smartfire] — Python Proflame 2 controller, and the source of the
  command-byte bit layout. Its frame structure
  was derived independently of ours and agrees exactly: 7 words of 13 bits,
  sync `11`, a start guard bit, 8 data bits, a padding bit set only in the
  first word, parity, an end guard bit, Manchester `10`/`01`.

  Its checksum formula is the same function as ours for all 256 command
  values, with `K = (c_high << 4) | c_low`. It hardcodes its own remote's
  constants, which come to `K1 = 0xd0` and `K2 = 0x07` — not ours — so that
  part of it does not transfer between remotes, which is why we derive `K`
  from a frame instead.

  It also reports that the fireplace echoes a successful command back
  verbatim. We have not confirmed that; see `docs/MAPPING.md`.

[smartfire]: https://github.com/johnellinwood/smartfire

## Related work and acknowledgments

- [smartfire](https://github.com/johnellinwood/smartfire) by John Ellinwood
  (2020, GPL-3.0) — the original public Proflame 2 reverse engineering, plus a
  YardStick One-based controller. Its published bit layout turned our field
  mapping from an open-ended hunt into eight fields to confirm, and its
  checksum write-up corroborated the relation we had derived independently.
  Where our findings differ (per-remote checksum constants, the echo
  question), the differences are documented above and in `docs/MAPPING.md`
  rather than papered over. Its issue tracker asks how to clone another
  remote's identity ([smartfire#1]); deriving the constants from one captured
  frame, as `Remote.from_frame` does, is this library's answer.
- [rtl_433][rtl-433-commit] carries a Proflame 2 decoder (receive-only,
  by Christian W. Zuckschwerdt, building on smartfire's decode) — the easiest
  way to watch frames with an RTL-SDR and a useful independent check on any
  capture.
- [HACS-Proflame2](https://github.com/jeffgregx2/HACS-Proflame2) by jeffgregx2
  (GPL-3.0) — an actively developed Home Assistant integration for the same
  appliances, driving its own radio hardware (a LilyGO T-Embed CC1101 or a
  YardStick One) with guided learning and, on the LilyGO, live listening. It
  carries its own protocol implementation; this library exists so that
  implementations like it would not have to.
- The `tests/cmd.csv` packet table — 220 decoded packets from five remotes,
  recorded by rtl_433 users and aggregated into one file by kaechele in
  [rtl_433#1905][rtl-433-1905], the thread that grew rtl_433's decoder. It
  reached this project through an earlier prototype, and the checksum
  relation was first solved from it; it is kept as regression data. Later
  work in the same thread (2025) reports generating the constants for
  arbitrary serial numbers directly — the serial-to-key mapping this library
  sidesteps by deriving keys from one captured frame.

One measured divergence worth stating: smartfire's notes and the rtl_433
decoder put the symbol period near 414 µs (≈2.4 kBd), where every capture of
our handset quantizes cleanly at 450 µs. Whether that is a hardware revision
difference or a measurement-methodology one is open; the decoder here tracks
what our captures show.

[smartfire#1]: https://github.com/johnellinwood/smartfire/issues/1
[rtl-433-commit]: https://github.com/merbanan/rtl_433/commit/21d7fadef51bed39e9734b2c02b8d828bbe77453
[rtl-433-1905]: https://github.com/merbanan/rtl_433/issues/1905
