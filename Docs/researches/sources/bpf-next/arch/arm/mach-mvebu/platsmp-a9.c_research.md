# Research: sources/bpf-next/arch/arm/mach-mvebu/platsmp-a9.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/platsmp-a9.c`
Purpose: SMP operations for MVEBU Cortex-A9 parts (Armada 375/38x). Important symbols: `mvebu_cortex_a9_boot_secondary()`, `armada_38x_secondary_init()`, hotplug hooks `armada_38x_cpu_die()` / `armada_38x_cpu_kill()`, and three `CPU_METHOD_OF_DECLARE()` bindings. Dependencies: system controller or PMSU boot-address programming, wakeup IPI support, reset deassert, PMSU idle-exit/suspend helpers. Integration role: provides DT-selected `smp_operations` for booting secondaries and handling hotplug resume state. Risks/study notes: behavior is SoC-conditional at runtime (`armada375` vs others); boot correctness depends on external firmware/monitor honoring programmed resume vectors.
