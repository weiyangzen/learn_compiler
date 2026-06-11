# Research: sources/bpf-next/arch/loongarch/kernel/idle.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/idle.c`
Purpose: C wrapper around the assembly idle instruction path. Important symbol is `arch_cpu_idle()`, which calls `__arch_cpu_idle()` then disables local IRQs on return. Dependencies are `asm/idle.h` and raw IRQ primitives. Integration role: cpuidle arch hook paired with the special interrupt window handling in `genex.S`. Study note: the post-idle IRQ disable is part of the scheduler/idle-loop contract rather than a generic “leave IRQs enabled” behavior.
