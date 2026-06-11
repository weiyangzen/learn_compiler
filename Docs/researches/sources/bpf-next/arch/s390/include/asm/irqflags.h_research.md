# Research: sources/bpf-next/arch/s390/include/asm/irqflags.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/irqflags.h`
Implements local interrupt mask manipulation using s390 PSW/system-mask instructions: `stosm`, `stnsm`, and `ssm`. Key API is `arch_local_save_flags()`, `arch_local_irq_save()`, enable/disable helpers, and `arch_local_irq_restore()` which only re-enables when saved flags had `ARCH_IRQ_ENABLED`. Integration is generic irqflags plus KMSAN-specific attribute handling; risk is that restore intentionally ignores enabled->external-only distinctions beyond the saved `ARCH_IRQ_ENABLED` bit pair.
