# Research: sources/bpf-next/drivers/gpio/gpio-sl28cpld.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-sl28cpld.c`
- Purpose: Kontron SL28 CPLD GPIO wrapper that instantiates the generic regmap GPIO core for bidirectional, input-only, or output-only 8-bit blocks.
- Important symbols/config: three block types (`SL28CPLD_GPIO/GPI/GPO`), per-type register offsets, `sl28cpld_gpio_irq_init()` building a tiny `regmap_irq_chip` for the full GPIO flavor.
- Dependencies/integration: requires a parent device regmap, a `reg` property giving the base offset within the CPLD space, and reuses `devm_gpio_regmap_register()`.
- Risks: interrupt support exists only for the bidirectional flavor and only if `"interrupt-controller"` is present; all logic depends on the parent regmap being available.
- Study notes: `GPIO_REGMAP_ADDR(base + GPIO_REG_DIR)` is used because a legitimate direction register can live at address zero; this driver is mostly configuration glue around `gpio-regmap`.
