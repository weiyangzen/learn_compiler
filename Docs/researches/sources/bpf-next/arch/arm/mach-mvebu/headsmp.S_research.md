# Research: sources/bpf-next/arch/arm/mach-mvebu/headsmp.S

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/headsmp.S`
Purpose: secondary CPU entry for Armada XP; it switches to BE8 if needed, calls `ll_add_cpu_to_smp_group()` and `ll_enable_coherency()`, then branches to generic `secondary_startup`. Dependencies: ARM low-level SMP/coherency helpers from other MVEBU assembly. Integration role: this is the physical boot target written by SMP bring-up code. Risks/study notes: hardwired early-boot path with no validation; correctness depends on cache/coherency state and external boot-address programming.
