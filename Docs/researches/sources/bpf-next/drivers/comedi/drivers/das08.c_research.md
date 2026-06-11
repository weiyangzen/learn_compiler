# Research: sources/bpf-next/drivers/comedi/drivers/das08.c

Source group: `group-001204-03d213c133fd`
Grouped report: `Docs/researches/groups/group-001204-03d213c133fd_research.md`

## `sources/bpf-next/drivers/comedi/drivers/das08.c`
- Purpose and integration: shared Comedi core for DAS08-family boards across ISA/PCI/PCMCIA; `das08_common_attach()` builds up to 6 subdevices (AI, AO, DI, DO, 8255, 8254) from `struct das08_board_struct`.
- Important symbols/configuration: register map macros for AI/status/control/AO; per-board AI range tables and gainlists; `das08_ai_insn_read()` handles three wire encodings (`das08_encode12`, `das08_pcm_encode12`, `das08_encode16`) and shares the control register between AI mux and digital outputs via `devpriv->do_mux_bits`.
- Risks and study notes: no command/streaming AI path here, only insn-style I/O; 16-bit JR decoding relies on a documented but uncertain sign-magnitude assumption; DO and AI mux share one register, so the spinlock around control writes is central to correctness.
