# Research: sources/bpf-next/include/linux/irqchip/irq-madera.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/irq-madera.h`
Purpose: IRQ numbering and convenience wrappers for Cirrus Logic Madera codec MFD child drivers. Important symbols: enumerated IRQ indices `MADERA_IRQ_*`, `MADERA_NUM_IRQ`, and helper wrappers `madera_get_irq_mapping()`, `madera_request_irq()`, `madera_free_irq()`, `madera_set_irq_wake()`. Dependencies: interrupt API, `struct madera` from the MFD core, and regmap-IRQ support assumed through `regmap_irq_get_virq()`. Risks/study notes: wrappers gracefully handle absent `irq_dev`, but drivers still need to check negative mappings; the numbering is effectively an internal ABI between the codec IRQ block and children.
