# Research: sources/bpf-next/drivers/dma/tegra210-adma.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/tegra210-adma.c`
Implements the newer Tegra ADMA controller using `virt-dma`, focused primarily on cyclic audio-style transfers. Key structures are `tegra_adma_chip_data`, `tegra_adma_chan_regs`, `tegra_adma_desc`, `tegra_adma_chan`, and `tegra_adma`; SoC-specific register layouts and global-page behavior are abstracted through function pointers and bitfield metadata in `tegra_adma_chip_data`. It depends on `virt-dma`, runtime PM, OF/IRQ helpers, and per-SoC `of_match` data for Tegra210/186/264. Integration role: provides DMAEngine cyclic support, reserves AHUB request lines (`sreq_index`), programs channel/global registers, and preserves active channel state across runtime suspend/resume. Risks/study points: request-line reservation is global and direction-sensitive, pause/resume assumes an active `tdc->desc`, residue tracking is based on wrapped transfer-status counters, and only 4-byte bus widths are advertised.
