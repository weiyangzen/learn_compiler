# Research: sources/bpf-next/arch/s390/include/asm/irq.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/irq.h`
Defines the arch IRQ namespace: base IRQ numbers, external interruption codes, per-CPU `irq_stat` indexed by `enum interruption_class`, external IRQ registration API, and subclass mask support for CR0 programming. `inc_irq_stat()` updates per-CPU counters, while `CR0_IRQ_SUBCLASS_MASK` aggregates enabled subclass bits from control-register definitions. Integration is with low-level interrupt dispatch and control-register management; study focus should be mapping interruption classes to real handlers and how subclass registration manipulates CR0.
