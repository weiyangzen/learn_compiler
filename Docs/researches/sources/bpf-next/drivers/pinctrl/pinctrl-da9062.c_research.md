# Research: sources/bpf-next/drivers/pinctrl/pinctrl-da9062.c

Source group: `group-003017-6e57b18f17d1`
Grouped report: `Docs/researches/groups/group-003017-6e57b18f17d1_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-da9062.c`
- Purpose: GPIO-focused subset of a DA9062 PMIC pinctrl driver; it explicitly leaves alternate pinmux support as TODO and mainly wraps GPIO mode, bias, and IRQ translation.
- Important symbols: `struct da9062_pctl`, mode constants `DA9062_PIN_*`, `da9062_pctl_{get,set}_pin_mode()`, GPIO ops, `da9062_gpio_set_config()`, and `da9062_gpio_to_irq()`.
- Dependencies/integration: platform child of the DA9062 MFD core, consuming `da9062->regmap` and `da9062->regmap_irq`; only registers as a gpiochip when the parent firmware node advertises `gpio-controller`.
- Behavior notes: pin mode is cached in `pin_config[]` and reused when switching back to output; input direction also programs active-low/high polarity in hardware based on gpiolib metadata.
- Risks/study notes: there is no pinctrl/pinmux registration yet, so only GPIO clients can use it. Bias rules are mode-sensitive and enforced in software, which means call order matters when debugging `set_config()` failures.
