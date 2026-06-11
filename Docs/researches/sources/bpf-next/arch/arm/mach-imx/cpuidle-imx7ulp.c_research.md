# Research: sources/bpf-next/arch/arm/mach-imx/cpuidle-imx7ulp.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/cpuidle-imx7ulp.c`
- Purpose: cpuidle driver for i.MX7ULP WAIT/STOP states.
- Important symbols: `imx7ulp_enter_wait()`, `imx7ulp_cpuidle_driver`, `imx7ulp_cpuidle_init()`.
- Dependencies/integration/risk: just toggles low-power mode around `cpu_do_idle()`; correctness depends on `imx7ulp_set_lpm()` implementation outside this subset.
