# Research: sources/bpf-next/include/linux/gpio/regmap.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/gpio/regmap.h`
- Purpose: generic GPIO controller adapter on top of `regmap`.
- Important symbols/config: `struct gpio_regmap_config` supplies parent/regmap/fwnode/label, GPIO counts/names, register base addresses and stride, `ngpio_per_reg`, optional IRQ domain or `regmap_irq_chip`, fixed-direction bitmap, translation callback `reg_mask_xlate`, valid-mask init callback, and driver-private data. Macros `GPIO_REGMAP_ADDR_ZERO` / `GPIO_REGMAP_ADDR()` encode special zero-address handling.
- Dependencies/integration: ties together `regmap`, gpiolib, optional `CONFIG_REGMAP_IRQ`, and optional IRQ domain creation. Public lifecycle is `gpio_regmap_register()`, `gpio_regmap_unregister()`, `devm_gpio_regmap_register()`, and drvdata getter.
- Risks: register-base combination rules are documented here and easy to violate; direction register exclusivity and output/input-only cases are contract-critical.
- Study notes: this is a higher-level alternative to `gpio/generic.h`, favoring abstract register access and optional regmap-irq auto-wiring.
