# Research: sources/bpf-next/arch/loongarch/include/asm/irq_regs.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/irq_regs.h`
Provides per-thread current IRQ register tracking. `get_irq_regs()` and `set_irq_regs()` read/write `current_thread_info()->regs`, advertising `ARCH_HAS_OWN_IRQ_REGS`. Integration is generic IRQ tracing/debugging.
