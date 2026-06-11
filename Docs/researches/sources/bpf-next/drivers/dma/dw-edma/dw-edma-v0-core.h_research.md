# Research: sources/bpf-next/drivers/dma/dw-edma/dw-edma-v0-core.h

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-edma/dw-edma-v0-core.h`
- Minimal declaration header exporting `dw_edma_v0_core_register()`.
- Integration note: keeps the core registration boundary narrow; all other v0 internals remain private to the implementation files.
- Study note: this makes the runtime dispatch explicit from `dw-edma-core.c`.
