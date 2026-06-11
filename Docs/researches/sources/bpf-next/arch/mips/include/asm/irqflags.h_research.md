# Research: sources/bpf-next/arch/mips/include/asm/irqflags.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/irqflags.h`
- Purpose: low-level local interrupt enable/disable/save/restore primitives and assembly tracing hooks.
- Important symbols/config: fast `di/ei` paths for `CONFIG_CPU_HAS_DIEI`, fallback externs otherwise, `arch_local_save_flags`, `arch_irqs_disabled*`, and assembly macros `TRACE_IRQS_*`.
- Dependencies/integration/risk: depends on hazard macros and CPU status register semantics. Highly correctness-sensitive; restore path has separate “slow, safe” and “fast, dangerous” logic depending on `CONFIG_IRQ_MIPS_CPU`.
