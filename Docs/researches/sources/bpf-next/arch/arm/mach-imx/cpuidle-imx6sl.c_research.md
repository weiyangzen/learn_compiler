# Research: sources/bpf-next/arch/arm/mach-imx/cpuidle-imx6sl.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/cpuidle-imx6sl.c`
- Purpose: cpuidle driver for i.MX6SL WAIT mode with a documented clock workaround.
- Important symbols: `imx6sl_enter_wait()`, `imx6sl_cpuidle_driver`, `imx6sl_cpuidle_init()`.
- Dependencies/integration/risk: depends on `imx6sl_set_wait_clk()` workaround not shown here; sequence around `imx6_set_lpm()` is simple but hardware-specific.
