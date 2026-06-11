# Research: sources/bpf-next/include/linux/irqhandler.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqhandler.h`
Purpose: breaks include cycles by defining the common interrupt flow-handler typedef. Key symbol: `typedef void (*irq_flow_handler_t)(struct irq_desc *desc);`. Dependencies: forward declaration of `struct irq_desc`. Risks/study notes: none beyond its role as a shared type anchor.
