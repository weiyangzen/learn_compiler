# Research: sources/bpf-next/drivers/irqchip/irq-madera.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-madera.c`
- Purpose: regmap-backed interrupt controller integration for Cirrus Logic Madera codecs.
- Important symbols: static `madera_irqs[]`, `madera_irq_chip` (`regmap_irq_chip`), PM hooks `madera_suspend*/resume*`, `madera_irq_probe()/remove()`.
- Dependencies/integration: depends on the parent MFD `struct madera`, `regmap_add_irq_chip()`, runtime PM, and IRQ trigger information either from pdata or parent IRQ descriptor.
- Risks: driver rejects edge-triggered host IRQs entirely; PM logic temporarily disables the host IRQ because runtime PM access to codec registers is unavailable during system suspend/resume windows.
- Study notes: unlike most files here, this delegates almost all register-level interrupt bookkeeping to regmap-irq infrastructure.
