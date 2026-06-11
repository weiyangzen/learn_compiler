# Research: sources/bpf-next/drivers/media/radio/radio-terratec.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-terratec.c`
- Purpose: TerraTec ActiveRadio ISA driver layered on the `radio-isa` framework.
- Key symbols/config: `terratec_s_frequency()` computes a 25-bit shift sequence from the requested frequency plus 10.7 MHz IF, `terratec_s_mute_volume()` writes an 8-bit duplicated channel volume word, and fixed I/O port support is limited to `0x590`.
- Dependencies/integration: board-specific I/O sequencing plugs into `radio_isa_ops`; the framework supplies the generic V4L2-facing logic.
- Risks/study notes: comments explicitly admit the protocol is poorly understood; the frequency programming path is pure magic-number bit-banging, so this file is best read as preserved reverse-engineering rather than maintainable algorithmic code.
