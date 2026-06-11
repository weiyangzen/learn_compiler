# Research: sources/bpf-next/drivers/dma/hisi_dma.c

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/hisi_dma.c`
PCI DMAEngine driver for HiSilicon Kunpeng DMA, with two hardware layouts split by PCI revision (`HIP08` vs `HIP09`). It uses queue-pair submission/completion rings in coherent memory (`sq`/`cq`), `virt-dma` descriptors, per-queue MSI IRQs, and layout-specific register programming in helpers such as `hisi_dma_init_hw_qp()` and `hisi_dma_reset_or_disable_hw_chan()`. Integration is through `hisi_dma_probe()`, DMAEngine memcpy-only registration, hardware queue enable/disable sequencing, optional debugfs register dumps, and revision-based resource sizing (`chan_num`, `msi_num`, queue base). Risks are weak completion validation in `hisi_dma_irq()` (it checks CQ status but not a visible valid-bit toggle), reset/poll timeout dependence, and heavy layout branching that can hide HIP08/HIP09 divergence bugs.
