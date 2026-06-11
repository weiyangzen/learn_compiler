# Research: sources/bpf-next/drivers/ata/pata_pxa.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_pxa.c`
DMA-capable platform PATA driver for PXA, using `dmaengine` instead of legacy BMDMA hardware. Important symbols are `struct pata_pxa_data`, SG preparation in `pxa_qc_prep()`, command/DMA sequencing through `pxa_bmdma_setup()/start()/stop()`, DMA completion callback `pxa_ata_dma_irq()`, and register layout derived from `struct pata_pxa_pdata` (`reg_shift`, `irq_flags`). Dependencies include platform resources for CMD/CTL/DMA/IRQ, `dmaengine`, libata BMDMA/SFF hooks, and platform data from `linux/platform_data/ata-pxa.h`. Risks/study notes: ATAPI DMA is explicitly unsupported, the driver assumes a DMA slave channel named `"data"`, and `pxa_bmdma_stop()` appears to log a timeout when `wait_for_completion_timeout()` succeeds, suggesting the timeout condition is inverted.
