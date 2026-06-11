# Research: sources/bpf-next/drivers/dma/dw-axi-dmac/Makefile

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-axi-dmac/Makefile`
- Build glue: enables `dw-axi-dmac-platform.o` when `CONFIG_DW_AXI_DMAC` is set.
- No logic here, but it marks the AXI DMAC implementation as a single-object platform driver rather than splitting transport/core objects.
- Study note: useful for understanding link boundaries; almost all implementation details therefore live in `dw-axi-dmac-platform.c` plus the private header.
