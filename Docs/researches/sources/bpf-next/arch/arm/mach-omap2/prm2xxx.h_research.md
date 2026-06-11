# Research: sources/bpf-next/arch/arm/mach-omap2/prm2xxx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm2xxx.h`
- Purpose: OMAP2 PRM register-address and offset definitions for global PRCM registers and module-local PM/RM registers.
- Important symbols: `OMAP2420_PRM_REGADDR`, `OMAP2430_PRM_REGADDR`, `OMAP2_RM_RSTCTRL`, `OMAP2_PM_PWSTCTRL`, wakeup register offsets (`PM_WKEN`, `PM_WKST`, `PM_WKDEP`).
- Dependencies/integration: used by OMAP2 PRM C code and by code needing hard register addresses like `sdrc2xxx.c`.
- Risks/study notes: contains both absolute address macros and relative register offsets; consumers must know which access style they need.
