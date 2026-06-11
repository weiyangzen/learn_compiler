# Research: sources/bpf-next/drivers/irqchip/irq-ti-sci-inta.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-ti-sci-inta.c`
Purpose: TI K3 Interrupt Aggregator driver providing both an IRQ domain and MSI domain, with dynamic TI-SCI resource programming for VINTs and global events. Key symbols are `ti_sci_inta_vint_desc`, `ti_sci_inta_event_desc`, request/release resource hooks on the irqchip, chained `ti_sci_inta_irq_handler()`, and MSI plumbing via `ti_sci_inta_msi_set_desc()`. Dependencies are TI-SCI RM APIs/resources, parent interrupt controller mapping rules (`ti,interrupt-ranges`), MMIO status registers, OF phandles for unmapped-event sources, and MSI core helpers. Integration role: child IRQ allocation is split: `irq_domain_alloc()` only seeds Linux metadata, while real TI-SCI event/VINT allocation happens lazily in `.irq_request_resources` to avoid deadlock. Risks/study notes: freeing a last event tears down the parent VINT IRQ too; unmapped-event sources rewrite device IDs to the aggregator’s own TI-SCI ID; trigger handling only accepts rising or level-high MSI semantics.
