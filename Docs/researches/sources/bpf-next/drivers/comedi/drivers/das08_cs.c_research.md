# Research: sources/bpf-next/drivers/comedi/drivers/das08_cs.c

Source group: `group-001204-03d213c133fd`
Grouped report: `Docs/researches/groups/group-001204-03d213c133fd_research.md`

## `sources/bpf-next/drivers/comedi/drivers/das08_cs.c`
- Purpose and integration: PCMCIA wrapper for a single DAS08-compatible card, `pcm-das08`, delegating all functional setup to `das08_common_attach()`.
- Important symbols/configuration: `das08_cs_boards[]` fixes 12-bit AI, `das08_pcm_encode12`, 3 DI/3 DO, and 16 I/O bytes; `das08_cs_auto_attach()` uses `comedi_pcmcia_enable()`, then sets `dev->board_ptr` and allocates `das08_private_struct`.
- Risks and study notes: single-board hardcoding means there is no per-card probe differentiation; command support is explicitly absent, so this is basic insn-driven support only.
