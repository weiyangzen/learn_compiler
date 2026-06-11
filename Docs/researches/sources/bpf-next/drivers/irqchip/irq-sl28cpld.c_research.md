# Research: sources/bpf-next/drivers/irqchip/irq-sl28cpld.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-sl28cpld.c`
Purpose: tiny regmap-backed IRQ controller driver for an SL28 CPLD block exposing 8 lines. Core symbols are the `sl28cpld_irqs[]` descriptors, `struct sl28cpld_intc`, and `devm_regmap_add_irq_chip_fwnode()` setup using `INTC_IE` and `INTC_IP`. Dependencies are a parent device-provided `regmap`, one platform IRQ, and a `reg` property used as the block base offset inside the parent register map. Integration role: this is a thin wrapper that converts a sub-block in a larger CPLD register map into a standard regmap IRQ chip. Risks/study notes: the driver assumes exactly one register block (`num_regs = 1`) and 8 lines; failure modes are mostly missing parent regmap or malformed `reg` property.
