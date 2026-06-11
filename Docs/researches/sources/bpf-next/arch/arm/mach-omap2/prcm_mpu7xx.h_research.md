# Research: sources/bpf-next/arch/arm/mach-omap2/prcm_mpu7xx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prcm_mpu7xx.h`
- Purpose: DRA7xx PRCM_MPU register map, structurally similar to OMAP54xx.
- Important symbols: `DRA7XX_PRCM_MPU_BASE`, instance offsets for device/PRM/CM C0/C1, and CPU clkctrl offsets.
- Dependencies/integration: meant to plug into the same PRCM_MPU access model as OMAP4/5.
- Risks/study notes: the header defines `DRA7XX_PRCM_MPU_REGADDR()` but later uses `DRA7XX_MPU_PRCM_REGADDR(...)` in two macros; that visible name mismatch looks like a likely bug in the generated header.
