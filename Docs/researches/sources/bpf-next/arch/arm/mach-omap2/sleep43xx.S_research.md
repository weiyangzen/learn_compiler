# Research: sources/bpf-next/arch/arm/mach-omap2/sleep43xx.S

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/sleep43xx.S`
- Purpose: AM43xx SRAM suspend/resume assembly for MPU/EMIF/RTC-only modes, including L2 handling, EMIF poweroff control, RTC PMIC-assisted power loss, and resume restoration.
- Important symbols: `am43xx_do_wfi`, `am43xx_resume_from_deep_sleep`, `am43xx_pm_sram`, `AM43XX_PRM_EMIF_CTRL_OFFSET`, RTC PMIC bits, and optional L2 secure monitor operations.
- Dependencies/integration: consumes AM43xx CM/PRM constants, EMIF SRAM callbacks, PM layout offsets, secure monitor constants, and `WFI_FLAG_*`.
- Risks/study notes: combines AM33xx-style suspend flow with AM43xx-specific RTC-only and EMIF poweroff behavior. It preloads RTC virtual mappings to avoid page walks after DDR disappears, which is a subtle but critical detail.
