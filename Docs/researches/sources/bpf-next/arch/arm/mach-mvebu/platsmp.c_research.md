# Research: sources/bpf-next/arch/arm/mach-mvebu/platsmp.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/platsmp.c`
Purpose: SMP support for Armada XP and the special-case MV98DX3236. Important symbols: `armada_xp_boot_secondary()`, `armada_xp_smp_prepare_cpus()`, `armada_xp_sync_secondary_clk()`, hotplug hooks, `armada_xp_smp_ops`, `mv98dx3236_resume_set_cpu_boot_addr()`, `mv98dx3236_smp_ops`. Dependencies: PMSU, coherency helpers, DT clock/bootrom nodes, CPU hotplug state machine. Integration role: validates CPU count, forces coherency/cache setup, synchronizes secondary CPU clocks to the boot CPU, verifies BootROM mapping, and registers DT CPU methods. Risks/study notes: many paths `panic()` on DT inconsistencies, so bad firmware description is fatal; secondary clock sync ignores most clock API failures.
