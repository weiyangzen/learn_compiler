# Research: sources/bpf-next/drivers/ata/sata_sil.c

Source group: `group-001051-8b87ff9c4e9b`
Grouped report: `Docs/researches/groups/group-001051-8b87ff9c4e9b_research.md`

## `sources/bpf-next/drivers/ata/sata_sil.c`
Purpose: PCI/libata driver for older Silicon Image SATA controllers (`3112`, `3512`, `3114`) including ATI-branded variants. Important symbols/config: `sil_port[]` offset table, per-board `sil_port_info[]` flags (`SIL_FLAG_NO_SATA_IRQ`, `SIL_FLAG_RERR_ON_DMA_ACT`, `SIL_FLAG_MOD15WRITE`), model-string quirk table `sil_quirks[]`, and custom interrupt/BMDMA paths in `sil_host_intr()` and `sil_bmdma_*()`. Dependencies/integration: plugs into `ata_bmdma32_port_ops`, uses PCI MMIO BAR 5, DMI-based `sil_broken_system_poweroff()`, and standard libata activation/resume flows. Risks: PRD DMA addresses are truncated to `u32`, quirk matching is string-based and pessimistic, some chips mis-handle SATA IRQ masking so SError must be cleared manually, and HSM state mismatches escalate to port freeze. Study notes: `sil_set_mode()` writes a controller-specific transfer-mode register after generic `ata_set_mode()`, and `sil_init_controller()` applies FIFO and errata setup before host activation.
