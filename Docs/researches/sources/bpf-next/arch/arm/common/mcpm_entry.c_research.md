# Research: sources/bpf-next/arch/arm/common/mcpm_entry.c

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/common/mcpm_entry.c`
Purpose: Core C-side implementation of Multi-Cluster Power Management (MCPM): cluster/CPU state machine bookkeeping, power-up/down orchestration, entry vectors, race avoidance, and optional loopback/suspend support.

Important symbols/configuration: Global `struct sync_struct mcpm_sync`; entry-point controls `mcpm_set_entry_vector()` and `mcpm_set_early_poke()`; platform registration via `mcpm_platform_register()` and `platform_ops`; key flows are `mcpm_cpu_power_up()`, `mcpm_cpu_power_down()`, `mcpm_cpu_powered_up()`, `mcpm_cpu_suspend()`, `mcpm_sync_init()`. Internal helpers `__mcpm_*` manipulate shared cache-coherent state.

Dependencies/integration: Paired with `mcpm_head.S` assembly entry code and platform-specific `struct mcpm_platform_ops`. Uses cache maintenance helpers, CPU suspend/resume hooks, and a special arch spinlock due to logical-CPU identity reuse under bL switcher.

Risks/study notes: This file is central to power-state race avoidance; ordering (`dmb`, `sev`, cache sync) is the core algorithm. `mcpm_cpu_use_count` allows transient value `2` for a power-up racing with power-down, which is subtle but intentional. Any instrumentation or ABI drift with `mcpm_head.S`/`struct sync_struct` layout would be dangerous.
