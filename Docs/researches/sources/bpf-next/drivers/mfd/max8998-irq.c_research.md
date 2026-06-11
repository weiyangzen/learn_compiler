# Research: sources/bpf-next/drivers/mfd/max8998-irq.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/max8998-irq.c`
- MAX8998 interrupt backend: `max8998_irqs[]` maps logical IRQs to one of four status/mask register banks, `max8998_irq_chip` maintains software masks, `max8998_irq_thread()` bulk-reads IRQ1-IRQ4, applies masks, and dispatches nested IRQs through a simple IRQ domain.
- It integrates with the MAX8998 core via `max8998_write_reg/bulk_read`, `irq_base`, and `irq_domain`; `max8998_irq_resume()` replays pending interrupts after suspend. Risks/study notes: `max8998_irq_domain_map()` uses `struct max8997_dev *max8998`, which looks like a copy-paste type bug, and the backend relies on legacy manually allocated IRQ descriptors rather than regmap IRQ infrastructure.
