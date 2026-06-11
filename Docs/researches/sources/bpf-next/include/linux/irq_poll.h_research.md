# Research: sources/bpf-next/include/linux/irq_poll.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irq_poll.h`
Purpose: minimal API for IRQ polling, a deferred polling mechanism used by subsystems like block/networking when pure interrupt handling is undesirable. Key symbols: `struct irq_poll` with list/state/weight/callback, state bits `IRQ_POLL_F_SCHED` and `IRQ_POLL_F_DISABLE`, and lifecycle helpers `irq_poll_init()/sched()/complete()/enable()/disable()`. Dependencies: list management and an external implementation. Risks/study notes: semantics are entirely callback-driven; weight likely bounds work per run, so starvation/fairness analysis requires the implementation.
