# Research: sources/bpf-next/drivers/scsi/mvsas/mv_94xx.c

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mvsas/mv_94xx.c`
- Purpose: hardware-dispatch implementation for Marvell 94xx-family SAS/SATA HBAs, including revision-specific PHY tuning and SGPIO support.
- Important symbols: `mvs_94xx_init()` programs global/port state, per-PHY tuning, queues, interrupts, timers, and SGPIO; `set_phy_tuning()`, `set_phy_ffe_tuning()`, and `set_phy_rate()` apply revision-sensitive analog settings; `mvs_94xx_non_spec_ncq_error()` recovers tasks from non-specific NCQ errors; `mvs_94xx_gpio_write()` exposes SGPIO LED control; `mvs_94xx_dispatch` exports the family vtable.
- Dependencies: shared Marvell core plus `mv_94xx.h` register definitions, PCI revision IDs, and per-HBA tuning blobs in `mvi->hba_info_param`.
- Integration role: the newer-chip counterpart to `mv_64xx.c`, adding SGPIO and more involved PHY analog tuning under the same dispatch API.
- Risks: tuning paths are full of revision-dependent magic constants and hard-coded defaults, so regressions are easy when adding new silicon revisions. `mvs_94xx_fix_dma()` uses chained PRD handling only for A0/B0 and otherwise does nothing, reflecting fragile hardware workarounds rather than a uniform model.
- Study notes: the PHY setup sequence is stricter than 64xx: disable PHY, set SAS address, load tuning from HBA data/defaults, re-enable, then hard-reset and detect port type.
