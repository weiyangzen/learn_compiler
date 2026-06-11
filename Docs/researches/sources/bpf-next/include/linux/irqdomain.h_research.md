# Research: sources/bpf-next/include/linux/irqdomain.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqdomain.h`
Purpose: full IRQ domain translation framework, covering firmware specs, domain operations, domain objects, mapping/allocation helpers, hierarchy support, and fwnode utilities. Important symbols: `struct irq_fwspec`, `struct irq_domain_ops`, `struct irq_domain`, `struct irq_domain_info`, domain-creation helpers, mapping/allocation APIs, stock xlate/translate helpers, and MSI/IPI-specific helpers. Dependencies: OF/fwnode, radix tree, mutexes, irqdesc/irqchip/irqdata, optional hierarchy/MSI/debugfs support. Risks/study notes: this is the core abstraction layer between hardware interrupt numbers and Linux virqs; many helpers have config-dependent semantics, and the distinction between legacy, linear, tree, nomap, hierarchical, MSI, and IPI domains is the main conceptual map to study.
