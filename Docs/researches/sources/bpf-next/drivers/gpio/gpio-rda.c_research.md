# Research: sources/bpf-next/drivers/gpio/gpio-rda.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-rda.c`
- Purpose: RDA Micro GPIO controller using `gpio_generic_chip`, with optional bank IRQ support for only the lower 8 lines.
- Important symbols/config: register groups for output enable/value and interrupt control, `RDA_GPIO_IRQ_*_SHIFT`, `RDA_GPIO_IRQ_MASK`, `rda_gpio_set_irq()` programs edge/level semantics.
- Dependencies/integration: `device_property_read_u32(dev, "ngpios", ...)`, MMIO resource 0, optional parent IRQ 0, `gpio_generic_chip_init()`, chained IRQ flow through `gpio_irq_chip`.
- Risks: interrupt capability is partial (`status &= 0xff`); handler setup deserves scrutiny because `parent_handler_data` is assigned `rda_gpio` while `rda_gpio_irq_handler()` reads handler data as `struct gpio_chip *`; no debounce implementation despite `RDA_GPIO_DEBOUCE_SHIFT`.
- Study notes: set/unset interrupt type is encoded by writing combined bitfields into `RDA_GPIO_INT_CTRL_SET/CLR`; direction/data are fully delegated to generic-chip register wiring.
