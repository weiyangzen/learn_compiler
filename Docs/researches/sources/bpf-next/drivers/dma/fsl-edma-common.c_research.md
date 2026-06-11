# Research: sources/bpf-next/drivers/dma/fsl-edma-common.c

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/fsl-edma-common.c`
- Purpose: shared implementation for multiple Freescale/NXP eDMA generations: descriptor allocation, TCD construction, request enable/disable, mux setup, residue reporting, memcpy/slave/cyclic prep, and generic channel lifecycle.
- Important symbols: `fsl_edma_fill_tcd()`, `fsl_edma_set_tcd_regs()`, `fsl_edma_prep_slave_sg()`, `fsl_edma_prep_dma_cyclic()`, `fsl_edma_prep_memcpy()`, `fsl_edma_issue_pending()`, `fsl_edma_alloc/free_chan_resources()`.
- Dependencies/integration: relies on `fsl-edma-common.h` accessor macros to abstract 32/64-bit TCDs, endianness, and v2/v3/v4 register layouts. Hooks are called by SoC-specific probe/IRQ code in `fsl-edma-main.c`.
- Risks/study notes: minor-loop-offset encoding is central for FIFO/windowed peripherals and easy to misread. Residue computation reads live hardware addresses and reconstructs progress heuristically. Several code paths branch on driver flags, so behavior must be traced together with the matched `drvdata`.
