# Research: sources/bpf-next/drivers/pinctrl/pinctrl-aw9523.c

Source group: `group-003017-6e57b18f17d1`
Grouped report: `Docs/researches/groups/group-003017-6e57b18f17d1_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-aw9523.c`
- Purpose: full I2C pinctrl + pinmux + pinconf + gpiochip + nested-IRQ driver for the Awinic AW9523 16-pin expander, with reset sequencing and regmap-backed register access.
- Important symbols: `struct aw9523`, `struct aw9523_irq`, `aw9523_pins[]`, `aw9523_pmx[]`, `AW9523_REG_*` helpers, `aw9523_hw_init()`, `aw9523_init_gpiochip()`, `aw9523_init_irq()`, and regmap callbacks that model register holes/volatile/precious state.
- Dependencies/integration: built on Linux `regmap`, `gpio_chip`, `pinctrl`, `pinconf`, `pinmux`, threaded IRQs, optional `vio` regulator, and a mandatory reset GPIO; probe wires all of these together from an `i2c_client`.
- Behavior notes: the driver sets a conservative default state on init and optionally again on remove when power cannot be cut; pinconf maps generic configs onto AW9523 direction/output/drive-mode registers, with Port 0 supporting open-drain and Port 1 effectively fixed to push-pull.
- Risks/study notes: `aw9523_pmx_set_mux()` derives `pin` with `% AW9523_PINS_PER_PORT` before calling `AW9523_REG_PORT_MODE(pin)`, so pins 8-15 appear to update Port 0’s mode register instead of Port 1’s; that is the highest-value path to inspect first. Also note the irq thread returns `ret` values from `regmap_read()` even though the handler type is `irqreturn_t`, so error paths collapse into nonstandard IRQ return codes.
