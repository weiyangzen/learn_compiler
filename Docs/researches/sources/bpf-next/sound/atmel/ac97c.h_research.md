# Research: sources/bpf-next/sound/atmel/ac97c.h

Source group: `group-004206-2449397c041b`
Grouped report: `Docs/researches/groups/group-004206-2449397c041b_research.md`

## `sources/bpf-next/sound/atmel/ac97c.h`
- Purpose: register definitions and channel-assignment helpers for Atmel AC97C.
- Important symbols/config: defines controller register offsets, PDC alias macros, mode/status bits, event bits, sample-size/endianness flags, and `AC97C_CH_ASSIGN()`/`AC97C_CH_MASK()` for routing AC97 slots to channel A.
- Dependencies/integration: used by `ac97c.c` for MMIO programming and slot routing.
- Risks/study notes: the header only exposes channel A routing in visible code, matching the driver’s current two-channel playback/capture focus.
