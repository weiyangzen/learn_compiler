# Research: sources/bpf-next/arch/um/include/asm/irqflags.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/irqflags.h`
- Purpose: UML implementation of local IRQ enable/disable/save/restore.
- Important symbols: `arch_local_save_flags()`, `arch_local_irq_restore()`, `arch_local_irq_enable()`, `arch_local_irq_disable()`.
- Dependencies/integration: maps “IRQs” to host signal blocking via `um_get_signals()` and `{block,unblock}_signals()`.
- Risks/study notes: interrupt state in UML is signal-mask state, not hardware flags.
