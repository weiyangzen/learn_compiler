# Research: sources/bpf-next/arch/arm/mach-imx/cpuidle.h

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/cpuidle.h`
- Purpose: cpuidle init declarations with no-op stubs when `CONFIG_CPU_IDLE` is disabled.
- Important symbols: `imx5_cpuidle_init`, `imx6q_cpuidle_init`, `imx6sl_cpuidle_init`, `imx6sx_cpuidle_init`, `imx7ulp_cpuidle_init`.
- Dependencies/integration/risk: lightweight header, but it standardizes late-init call sites across machine files.
