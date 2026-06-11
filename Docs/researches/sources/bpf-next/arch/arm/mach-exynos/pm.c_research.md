# Research: sources/bpf-next/arch/arm/mach-exynos/pm.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-exynos/pm.c`
- Purpose: AFTR/cpuidle support for Exynos, including boot-vector setup, central-sequence handling, CPU register save/restore, and coupled-idle coordination for dual-core parts.
- Important symbols: `exynos_enter_aftr()`, `exynos_aftr_finisher()`, `exynos_cpu_save/restore_register()`, `cpuidle_coupled_exynos_data`, `exynos_cpu0_enter_aftr()`, `exynos_cpu1_powerdown()`.
- Dependencies/integration/risk: depends on PMU/sysram layout, firmware idle/resume ops, SCU, and SoC-specific wake logic; CPU0/CPU1 coordination uses polling and shared atomics, so ordering bugs can produce stuck idle or failed wakeups.
