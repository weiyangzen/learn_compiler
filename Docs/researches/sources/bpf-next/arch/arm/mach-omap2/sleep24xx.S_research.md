# Research: sources/bpf-next/arch/arm/mach-omap2/sleep24xx.S

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/sleep24xx.S`
- Purpose: OMAP24xx suspend/resume assembly trampoline for deep sleep around SDRC self-refresh and DLL reload.
- Important symbols: `omap24xx_cpu_suspend`, `omap24xx_cpu_suspend_sz`, hardcoded SDRC base constant `A_SDRC0_V`.
- Dependencies/integration: uses physical/virtual SDRC addresses and assumes inputs in `r0`/`r1`/`r2` are DLL control, `SDRC_DLLA_CTRL`, and `SDRC_POWER`.
- Risks/study notes: timing is fixed by spin loops, not dynamic polling except for wake wait. The path explicitly relies on post-WFI DPLL/DLL stabilization delays and is sensitive to exact hardware behavior.
