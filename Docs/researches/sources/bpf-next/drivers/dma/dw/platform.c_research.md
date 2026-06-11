# Research: sources/bpf-next/drivers/dma/dw/platform.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw/platform.c`
- Platform front-end for the AHB DMAC family: matches OF/ACPI/platform data, maps resources, acquires the optional `hclk`, enables runtime PM, invokes the chosen backend probe, and registers OF/ACPI DMA-controller translation hooks.
- Important functions are `dw_probe/remove/shutdown`, plus system sleep callbacks that disable/enable DMA around clock gating.
- Dependencies: `internal.h`, optional DT parsing via `dw_dma_parse_dt()`, optional ACPI/OF controller registration, runtime PM, and clocks.
- Integration role: bus glue for SoC-integrated DW DMAC deployments; it supplies `struct dw_dma_chip` and lifecycle management around the shared core.
- Risks/study notes: shutdown/suspend deliberately force PM get/put around disable because some platforms power DMA off unpredictably; that is a clue that ordering bugs here can be platform-specific and hard to reproduce.
