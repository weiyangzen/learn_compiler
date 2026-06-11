# Research: sources/bpf-next/drivers/scsi/mvsas/mv_94xx.h

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mvsas/mv_94xx.h`
- Purpose: register map, revision IDs, SGPIO definitions, and data layouts for the 94xx family.
- Important symbols: `VANIR_*_REV`, expanded host/global register enums, SGPIO register/bit definitions, `union reg_phy_cfg`, `struct mvs_prd_imt`, packed `struct mvs_prd`, and helper macros like `w_reg_set_enable`.
- Dependencies: Linux types and SAS link-rate enums from includers.
- Integration role: configuration contract for `mv_94xx.c` and the shared helpers operating on 94xx MMIO space.
- Risks: `union reg_phy_cfg` and `struct mvs_prd_imt` use C bitfields, which are compiler-layout-sensitive but acceptable here because they stay inside the driver. `MAX_LINK_RATE` is 6Gbps, so common helpers using `mvs_hw_max_link_rate()` become family-dependent through macro expansion.
- Study notes: this header carries much of the 94xx complexity, especially SGPIO and PHY analog register descriptions.
