# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/Makefile

Source group: `group-002184-25787b159447`
Grouped report: `Docs/researches/groups/group-002184-25787b159447_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/Makefile`
- Purpose: object list for building the `wave5` module/built-in object.
- Important symbols: `wave5-objs` aggregates `wave5-hw.o`, `wave5-vpuapi.o`, `wave5-vdi.o`, `wave5-vpu-dec.o`, `wave5-vpu.o`, `wave5-vpu-enc.o`, `wave5-helper.o`.
- Integration role: shows the code split: hardware backend, VDI/MMIO/DMA layer, decoder/encoder frontends, shared helpers, and API glue.
- Risks: object order can matter for unresolved symbols during partial refactors, but this file is otherwise straightforward.
- Study notes: this subset contains only part of the module; `wave5-vpuapi.c`, `wave5-vpu.c`, and encoder frontend are referenced but not shown.
