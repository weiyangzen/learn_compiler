# Research: sources/bpf-next/arch/s390/include/asm/irq_work.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/irq_work.h`
One-line arch capability declaration: `arch_irq_work_has_interrupt()` always returns `true`. This tells generic irq_work that s390 can raise an interrupt for queued work rather than relying on polling only. No other state is exposed.
