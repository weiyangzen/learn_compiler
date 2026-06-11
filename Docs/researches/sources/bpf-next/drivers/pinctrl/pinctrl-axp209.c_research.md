# Research: sources/bpf-next/drivers/pinctrl/pinctrl-axp209.c

Source group: `group-003017-6e57b18f17d1`
Grouped report: `Docs/researches/groups/group-003017-6e57b18f17d1_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-axp209.c`
- Purpose: PMIC-side pinctrl/gpio driver for AXP20x/AXP22x/AXP813 GPIO-capable pins, exposing mux states like GPIO in/out, LDO, and ADC through the parent MFD regmap.
- Important symbols: `struct axp20x_pctrl_desc`, per-variant `axp20x_data`/`axp22x_data`/`axp813_data`, `axp20x_gpio_get_reg()`, `axp20x_pmx_set_mux()`, `axp20x_build_funcs_groups()`, and `axp20x_pctl_probe()`.
- Dependencies/integration: platform driver under an `axp20x` MFD parent; uses parent `struct axp20x_dev->regmap`, Linux pinctrl/gpio frameworks, and DT compatibles `x-powers,axp209-gpio` / `axp221-gpio` / `axp813-gpio`.
- Behavior notes: mux support is data-driven per variant; LDO selection is intentionally not written by pinctrl because the regulator driver owns those bits.
- Risks/study notes: `axp20x_group_pins()` returns `*pins = (unsigned int *)&pctl->desc->pins[selector]`, which relies on `struct pinctrl_pin_desc` layout instead of referencing `.number` explicitly. Also function/group tables are generic while hardware capabilities are variant-specific, so the descriptor masks are the key constraint to verify when tracing behavior.
