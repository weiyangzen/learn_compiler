# Research: sources/bpf-next/drivers/ata/sata_sis.c

Source group: `group-001051-8b87ff9c4e9b`
Grouped report: `Docs/researches/groups/group-001051-8b87ff9c4e9b_research.md`

## `sources/bpf-next/drivers/ata/sata_sis.c`
Purpose: SiS SATA PCI driver with mixed handling for native SATA ports, combined SATA/PATA modes, and SCR access either through MMIO or PCI config space. Important symbols/config: `SIS_FLAG_CFGSCR`, `get_scr_cfg_addr()`, `sis_scr_cfg_read/write()`, and chipset-specific PMR/SCR offset handling in `sis_init_one()`. Dependencies/integration: uses `ata_bmdma_port_ops`, includes `sis.h` to borrow `sis_info133_for_sata` from the PATA driver, and conditionally maps BAR 5 when SCRs live in I/O space. Risks: `SCR_ERROR` is unavailable in PCI-config SCR mode, behavior changes by device ID and PMR combined-mode bits, and slave-link support is enabled only on some hybrid configurations. Study notes: the driver mutates the per-port info array at probe time to hand some channels off to the PATA profile while keeping SATA semantics for others.
