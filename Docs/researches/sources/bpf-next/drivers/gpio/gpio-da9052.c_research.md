# Research: sources/bpf-next/drivers/gpio/gpio-da9052.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-da9052.c`
Dialog DA9052 PMIC GPIO driver using per-pin nibble fields in DA9052 register space. The template `reference_gp` defines 16 sleeping GPIOs with `get`, `set`, direction, and `to_irq`; implementation depends on `da9052_reg_read/update`, status registers C/D, and `regmap_irq_get_virq()` for IRQ mapping. Study notes: direction/value encoding is highly register-format-specific, there is no explicit `get_direction`, and optional platform data can still force a legacy GPIO base.
