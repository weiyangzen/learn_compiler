# Research: sources/bpf-next/drivers/dma/fsl-edma-common.h

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/fsl-edma-common.h`
- Purpose: core definitions for the eDMA family: register bits, TCD layouts, driver flags, per-channel/engine structs, MMIO helpers, and tracepoint inclusion.
- Important symbols: `struct fsl_edma_hw_tcd`, `struct fsl_edma_hw_tcd64`, `struct fsl_edma3_ch_reg`, `struct fsl_edma_chan`, `struct fsl_edma_engine`, `struct fsl_edma_drvdata`; flags like `FSL_EDMA_DRV_SPLIT_REG`, `FSL_EDMA_DRV_TCD64`, `FSL_EDMA_DRV_ERRIRQ_SHARE`.
- Dependencies/integration: uses `_Generic` heavily to abstract register/TCD width and endian conversion; includes `fsl-edma-trace.h` after type definitions so trace events can decode TCD contents.
- Risks/study notes: this header is the abstraction boundary for multiple incompatible hardware generations. `edma_writeb()/writew()` intentionally swap byte offsets for big-endian IP, so raw pointer arithmetic elsewhere must stay consistent with these helpers.
