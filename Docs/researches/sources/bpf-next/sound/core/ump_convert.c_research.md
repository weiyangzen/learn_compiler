# Research: sources/bpf-next/sound/core/ump_convert.c

Source group: `group-004212-5d999dc399c4`
Grouped report: `Docs/researches/groups/group-004212-5d999dc399c4_research.md`

## `sources/bpf-next/sound/core/ump_convert.c`
Purpose: Stateless/scoped helpers for converting between UMP packets and legacy MIDI 1.0 byte streams.

Important symbols/configuration:
- Scaling helpers: `downscale_*`, `upscale_*` convert 7/14/16/32-bit controller/value widths.
- UMP -> legacy: `snd_ump_convert_from_ump` with helpers for system, MIDI1 CV, MIDI2 CV, and SysEx7.
- Legacy -> UMP: `snd_ump_convert_to_ump`, driven by `do_convert_to_ump`, with SysEx accumulation and RPN/NRPN/bank state in `ump_cvt_to_ump_bank`.

Dependencies/integration:
- Consumed by `ump.c` legacy rawmidi support.
- Depends on UMP message layout macros/unions from ALSA UMP headers.

Integration role:
- Bridges ABI and protocol differences between MIDI 2.0/UMP transport and byte-stream rawmidi clients.

Risks:
- Conversion is intentionally lossy in MIDI2 -> MIDI1 cases because high-resolution data is downscaled.
- RPN/NRPN assembly is stateful across bytes; malformed or partial controller sequences can yield dropped or delayed translated messages.
- SysEx conversion only handles UMP 7-bit data packets in the shown logic.

Study notes:
- Program change with bank select and RPN/NRPN translation are the most nuanced paths.
- The return value is byte size of completed output; zero often means “state updated, no full packet yet,” not necessarily an error.
