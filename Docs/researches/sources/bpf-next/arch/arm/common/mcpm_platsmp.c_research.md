# Research: sources/bpf-next/arch/arm/common/mcpm_platsmp.c

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/common/mcpm_platsmp.c`
Purpose: Bridges generic ARM SMP operations to MCPM for secondary bring-up and CPU hotplug.

Important symbols/configuration: `mcpm_boot_secondary()`, `mcpm_secondary_init()`, hotplug hooks `mcpm_cpu_kill()`, `mcpm_cpu_can_disable()`, `mcpm_cpu_die()`, and installer `mcpm_smp_set_ops()`.

Dependencies/integration: Uses `cpu_logical_map()` to derive physical `(cpu, cluster)` and delegates actual power work to `mcpm_*`. `secondary_startup` is used as the entry vector for secondary CPUs.

Risks/study notes: Small but topology-sensitive. It assumes `cpu_logical_map()` is accurate for current logical-to-physical mapping, which is especially relevant when combined with bL switcher behavior.
