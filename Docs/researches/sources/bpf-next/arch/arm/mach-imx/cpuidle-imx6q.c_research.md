# Research: sources/bpf-next/arch/arm/mach-imx/cpuidle-imx6q.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/cpuidle-imx6q.c`
- Purpose: cpuidle driver for i.MX6Q/DL with WFI and WAIT states plus FEC erratum gating.
- Important symbols: `imx6q_enter_wait()`, `num_idle_cpus`, `cpuidle_lock`, exported `imx6q_cpuidle_fec_irqs_used()/unused()`, `imx6q_cpuidle_init()`.
- Dependencies/integration/risk: WAIT is enabled only when all online CPUs are idle and reverts on exit; shared counter/locking must stay balanced, and FEC wakeup erratum handling disables the deep state dynamically.
