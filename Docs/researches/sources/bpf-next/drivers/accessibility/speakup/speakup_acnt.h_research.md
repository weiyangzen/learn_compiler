# Research: sources/bpf-next/drivers/accessibility/speakup/speakup_acnt.h

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/speakup_acnt.h`
- Purpose: Accent-PC-specific hardware/status definitions.
- Important symbols: `SYNTH_IO_EXTENT`, `SYNTH_CLEAR`, readable/writable status bits, and returned status characters such as `SYNTH_QUIET`, `SYNTH_FULL`, `SYNTH_ALMOST_EMPTY`, `SYNTH_SPEAKING`.
- Dependencies: consumed by Accent synth drivers.
- Integration role: narrows raw port protocol details into named constants used by `speakup_acntpc.c` and related code.
- Risks: protocol meaning is encoded as single-byte literals and bit masks; callers must know which port yields which status byte.
- Study notes: this file is purely device-protocol metadata.
