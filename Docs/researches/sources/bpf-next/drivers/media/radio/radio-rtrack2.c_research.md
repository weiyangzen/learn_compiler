# Research: sources/bpf-next/drivers/media/radio/radio-rtrack2.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-rtrack2.c`
- Purpose: RadioTrack II ISA driver implemented on top of the shared `radio-isa` framework.
- Key symbols/config: `zero()`/`one()` emit the hardware bit patterns, `rtrack2_s_frequency()` serializes a 15-bit frequency word after a fixed preamble, `rtrack2_g_signal()` reads signal presence, and module params `io[]`/`radio_nr[]` support up to two cards.
- Dependencies/integration: delegates most V4L2/device plumbing to `radio-isa.h`; this file is almost entirely the board-specific frequency/mute/signal logic.
- Risks/study notes: heavily timing- and port-sequence-driven with little abstraction; stereo capability is declared via framework metadata rather than custom logic here.
