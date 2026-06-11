# Research: sources/bpf-next/drivers/irqchip/irq-keystone.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-keystone.c`
- Purpose: TI Keystone IRQ source-aggregation controller built around a syscon register that reports pending source bits.
- Important symbols: `keystone_irq_device`, software `mask` field, `keystone_irq_handler()`, and the 28-source domain (`BIT_OFS` removes low 4 bits from the register encoding).
- Dependencies/integration: platform driver, syscon/regmap access, one requested parent IRQ, and a linear irqdomain with direct `handle_level_irq`.
- Risks/study notes: mask/unmask only modify the driver’s cached `mask`, not hardware state, so masked sources still trigger the parent and are filtered in software. The handler self-acks by writing the pending bitmap back to the syscon register before dispatching child IRQs.
