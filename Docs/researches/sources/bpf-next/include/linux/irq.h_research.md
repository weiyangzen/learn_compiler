# Research: sources/bpf-next/include/linux/irq.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irq.h`
Purpose: central generic IRQ core interface defining IRQ types/flags, `irq_data`, `irq_chip`, generic-chip helpers, handler registration, affinity/matrix allocation, and many chip/domain utility APIs. Important symbols: trigger/status enums, `struct irq_common_data`, `struct irq_data`, `struct irq_chip`, `struct irq_chip_generic`, `struct irq_domain_chip_generic*`, accessor helpers (`irqd_*`, `irq_get_*`, `irq_set_*`), built-in flow handlers, generic-chip setup helpers, and IPI helpers. Dependencies: architecture IRQ hooks, cpumasks, MSI, irqdesc/irqdomain, SMP conditionals, and I/O accessors; integration role is the primary contract between arch code, irqchips, irqdomains, and device drivers. Risks/study notes: many fields are private-by-convention and manipulated only through accessors; compile-time feature gates radically change behavior, and the number of helper layers makes hierarchy/affinity/MSI interactions easy places for bugs.
