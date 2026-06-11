# Research: sources/bpf-next/drivers/sh/intc/virq-debugfs.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/intc/virq-debugfs.c`
- Purpose: optional debugfs dump of IRQ-to-INTC-enum mappings, mainly for subgroup/virtual IRQ debugging.
- Key symbols/config: `intc_irq_xlate_show()` and `intc_irq_xlate_init()` create `debugfs/intc_irq_xlate`.
- Dependencies/integration: reads mapping state from `intc_irq_xlate_get()` in [`virq.c`](sources/bpf-next/drivers/sh/intc/virq.c).
- Risks: assumes mapping table entries exist for IRQ indices iterated; debug-only, so failure just loses visibility.
- Study notes: useful when validating descriptor-to-IRQ wiring, especially subgroup VIRQs.
