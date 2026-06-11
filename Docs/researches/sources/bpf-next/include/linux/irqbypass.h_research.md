# Research: sources/bpf-next/include/linux/irqbypass.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqbypass.h`
Purpose: IRQ bypass/offload manager API to pair IRQ producers and consumers through a shared `eventfd_ctx`. Important symbols: `struct irq_bypass_producer`, `struct irq_bypass_consumer`, and register/unregister APIs for each side; comments define the stop/add/start and delete ordering. Dependencies: lists and eventfd. Risks/study notes: design explicitly forbids 1:N pairings and requires unique eventfds per participant, so matching logic is intentionally simple; correctness hinges on optional quiesce/start callbacks around add/remove transitions.
