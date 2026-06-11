# Research: sources/bpf-next/drivers/dma/tegra186-gpc-dma.c

Source group: `group-001272-d294f231dcad`
Grouped report: `Docs/researches/groups/group-001272-d294f231dcad_research.md`

## `sources/bpf-next/drivers/dma/tegra186-gpc-dma.c`
- Purpose: DMAengine driver for Tegra186/194/234 GPC DMA, supporting slave SG, cyclic, memcpy, and memset, with software-managed SG sequencing per channel and SoC-specific pause/terminate behavior.
- Important symbols: `tegra_dma_chip_data` selects channel count, max transfer size, pause support, and terminate strategy; `tegra_dma_channel_regs` stores one programmed transfer image; `tegra_dma_sg_req` is one sub-transfer; `tegra_dma_desc` owns a sequence of sub-transfers; `tegra_dma_channel` tracks per-channel runtime state including reserved slave ID direction.
- Core flow: prep functions translate DMAengine requests into one or more `sg_req[]` register images; `tegra_dma_start()` writes the current image into hardware; ISR accounts transferred bytes, issues cyclic callbacks, and either reprograms the next SG item or completes the descriptor; `issue_pending()` also preloads the second SG entry for cyclic mode.
- Dependencies/integration: `virt-dma`, per-channel IRQs, reset control, OF DMA translation from slave/request ID, IOMMU stream ID programming into `MCSEQ`, and SoC match data distinguishing Tegra186/194/234 pause semantics.
- Visible risks: `tegra_dma_prep_slave_sg()` and `tegra_dma_prep_dma_cyclic()` reserve a slave ID before later validation/allocation steps, but visible failure exits do not release that reservation; `mmio_seq` is accumulated with `|=` across SG/cyclic loop iterations, so varying per-segment burst encodings would stack rather than replace; error exits after `tegra_dma_sid_reserve()` can therefore leave both configuration state and SID reservation stale until terminate/free.
- Study notes: this driver is useful for studying “software scatter-gather over simple hardware.” The hardware only executes one transfer image at a time, so the descriptor object is really a precomputed queue of register snapshots replayed by the ISR.
