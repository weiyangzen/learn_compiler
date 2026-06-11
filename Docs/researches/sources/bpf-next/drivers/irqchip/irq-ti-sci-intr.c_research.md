# Research: sources/bpf-next/drivers/irqchip/irq-ti-sci-intr.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-ti-sci-intr.c`
Purpose: TI K3 Interrupt Router driver that allocates output lines from TI-SCI and maps them onto a parent IRQ domain. Important symbols are `struct ti_sci_intr_irq_domain`, `ti_sci_intr_irq_domain_translate()`, `ti_sci_intr_alloc_parent_irq()`, and the simple parent-backed irqchip. Dependencies are TI-SCI RM `set_irq/free_irq`, a destination-IRQ resource pool, OF `ti,interrupt-ranges`, and a parent domain that may be GIC or another TI router. Integration role: on alloc, the driver reserves an output IRQ, translates it into the parent numbering space, allocates the parent IRQ, asks system firmware to route source->output, then exposes a hierarchical child IRQ. Risks/study notes: global trigger type vs per-line trigger type is selected from `ti,intr-trigger-type`; free path must release firmware routing, resource allocation, and parent IRQ in the right order.
