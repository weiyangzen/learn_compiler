# Research: sources/bpf-next/arch/um/include/shared/irq_kern.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/irq_kern.h`
- Purpose: kernel-side UML IRQ API.
- Important symbols: `UM_IRQ_ALLOC`, `um_request_irq()`, `um_request_irq_tt()`, `um_irq_timetravel_handler_used()`, `um_free_irq()`, `free_irqs()`.
- Dependencies/integration: implemented in `kernel/irq.c`; used broadly by drivers.
- Risks/study notes: the time-travel variant has stricter behavioral requirements than ordinary IRQ registration, especially around pending event scheduling and suspend/resume.
