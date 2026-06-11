# Research: sources/bpf-next/arch/arm/mach-imx/mach-imx6ul.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/mach-imx6ul.c`
- Purpose: DT machine descriptor for i.MX6UL/ULL/ULZ with revision printing, PM init, and reused cpuidle/cpufreq hooks.
- Important symbols: `imx6ul_init_irq()/machine()/late()`, compat list for UL/ULL/ULZ.
- Dependencies/integration/risk: uses `imx6sx_cpuidle_init()` despite different SoC naming, which is worth remembering when tracing idle behavior.
