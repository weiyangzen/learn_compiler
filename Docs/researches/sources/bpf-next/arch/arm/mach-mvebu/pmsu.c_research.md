# Research: sources/bpf-next/arch/arm/mach-mvebu/pmsu.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/pmsu.c`
Purpose: Power Management Service Unit support for Armada 370/XP/38x, covering cpuidle, CPU suspend, DFS, and boot-address workarounds. Important symbols: large PMSU register map, `mvebu_pmsu_set_cpu_boot_addr()`, `mvebu_setup_boot_addr_wa()`, `mvebu_v7_pmsu_init()`, `mvebu_v7_pmsu_idle_prepare()/exit()`, `armada_370_xp_pmsu_idle_enter()`, `armada_38x_do_cpu_suspend()`, cpuidle init variants, CPU PM notifier, `mvebu_pmsu_dfs_request()`. Dependencies: DT-matched PMSU MMIO, MBUS window helpers, SCU/power management, resume assembly stubs, CPU PM, platform-device registration. Integration role: it is the low-level power controller backend used by SMP, cpuidle, suspend, and DFS frequency transitions. Risks/study notes: state machine is delicate and architecture-specific; Armada 38x idle/hotplug are explicitly marked broken and disabled, some workaround calls ignore return values, and many helpers assume `pmsu_mp_base` is valid.
