# Research: sources/bpf-next/arch/arm/mach-omap2/prcm_mpu54xx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prcm_mpu54xx.h`
- Purpose: OMAP54xx PRCM_MPU register map, mirroring the OMAP4 pattern but with split PRM/CM instances per CPU cluster.
- Important symbols: `OMAP54XX_PRCM_MPU_REGADDR()`, `*_PRM_C0_INST`, `*_CM_C0_INST`, `*_PRM_C1_INST`, `*_CM_C1_INST`, and CPU clkctrl offsets.
- Dependencies/integration: shares prototypes via `prcm_mpu_44xx_54xx.h`; intended for later PRCM_MPU consumers that need OMAP5-specific offsets.
- Risks/study notes: only one fully resolved register address macro is provided for each CPU clkctrl; most other entries are offsets, so consumer patterns are not uniform.
