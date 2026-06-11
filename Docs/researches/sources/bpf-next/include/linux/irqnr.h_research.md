# Research: sources/bpf-next/include/linux/irqnr.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqnr.h`
Purpose: public helpers for enumerating and resolving Linux IRQ numbers/descriptors. Important symbols: `irq_get_nr_irqs()`, `irq_set_nr_irqs()`, `irq_to_desc()`, `irq_get_next_irq()`, and iteration macros `for_each_irq_desc`, `for_each_active_irq`, `for_each_irq_nr`, plus a reverse descriptor iterator. Dependencies: UAPI `irqnr.h` and `struct irq_desc`. Risks/study notes: the reverse iterator uses signed comparison on `irq`, so callers need the expected integer type; otherwise this is iteration scaffolding.
