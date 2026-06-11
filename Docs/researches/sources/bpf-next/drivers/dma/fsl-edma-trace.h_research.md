# Research: sources/bpf-next/drivers/dma/fsl-edma-trace.h

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/fsl-edma-trace.h`
- Purpose: tracepoint definitions for register I/O and TCD content logging in the eDMA driver family.
- Important symbols: event classes `edma_log_io`, `edma_log_tcd`; events `edma_readl/writel/readw/writew/readb/writeb` and `edma_fill_tcd`.
- Dependencies/integration: depends on `fsl_edma_engine` base address for offset logging and on `fsl_edma_get_tcd_to_cpu()` helpers to print either 32-bit or 64-bit TCDs uniformly.
- Study notes: useful for reconstructing programmed DMA transactions without instrumenting core logic; output is designed around MMIO offsets and decoded TCD fields.
