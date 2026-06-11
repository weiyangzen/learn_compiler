# Research: sources/bpf-next/arch/arm/mach-omap2/prcm_mpu44xx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prcm_mpu44xx.h`
- Purpose: OMAP4430 PRCM_MPU register map and address macros for CPU0/CPU1 local PRCM.
- Important symbols: `OMAP4430_PRCM_MPU_BASE`, `OMAP44XX_PRCM_MPU_REGADDR()`, instance offsets (`*_CPU0_INST`, `*_CPU1_INST`), and named register addresses like `OMAP4430_PM_CPU0_PWRSTCTRL`.
- Dependencies/integration: included by PRCM_MPU access code and by PRM instance code that treats PRCM_MPU as another partition.
- Risks/study notes: generated header with naming inconsistencies noted in comments; it exposes both offset macros and fully formed virtual addresses, so consumers need to use the right form.
