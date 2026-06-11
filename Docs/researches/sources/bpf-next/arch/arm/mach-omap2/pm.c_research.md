# Research: sources/bpf-next/arch/arm/mach-omap2/pm.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/pm.c`
Purpose: common OMAP2+ PM glue for suspend ops, oscillator latency storage, late PM initialization, and SoC-specific PM callback dispatch. Important symbols are `enable_off_mode`, `omap_common_suspend_init()`, `omap_pm_clkdms_setup()`, `omap_pm_ops`, and `omap2_common_pm_late_init()` which chains TWL/CPCAP registration, voltage late init, SmartReflex init, and `omap_pm_soc_init`. Dependencies include suspend core, CPU idle polling control, voltage layer, SmartReflex, clockdomain iteration, and SoC PM init hooks. Risk/study note: `omap2_common_pm_late_init()` unconditionally calls several optional init functions and ignores most return codes, so partial PM enablement is expected behavior.
