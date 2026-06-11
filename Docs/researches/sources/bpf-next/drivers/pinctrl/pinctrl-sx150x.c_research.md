# Research: sources/bpf-next/drivers/pinctrl/pinctrl-sx150x.c

Source group: `group-003023-2755f1fcc60e`
Grouped report: `Docs/researches/groups/group-003023-2755f1fcc60e_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-sx150x.c`
- Regmap-backed pinctrl/GPIO/IRQ driver for Semtech SX1501/2/3/4/5/6/7/8/9 I2C expanders; device behavior is almost entirely table-driven via `struct sx150x_device_data`.
- The per-chip data tables encode GPIO count, register addresses for pullup/pulldown/data/direction/IRQ sense/source, model family (`SX150X_123`, `456`, `789`), and pin descriptors; `SX150X_789` chips additionally expose an `oscio` pin with special handling.
- A custom regmap backend (`sx150x_regmap_reg_read/write()`) normalizes wildly different register widths/layouts into a logical 32-bit view, including `sx150x_maybe_swizzle()` for the awkward 16-pin `RegSense` byte ordering on SX1503/SX1506.
- Integration path: `sx150x_probe()` checks SMBus capabilities, builds the synthetic regmap, initializes hardware (`probe-reset`, misc/autoclear config, “normal mode”), registers pinctrl with generic pinconf DT mapping, adds gpiochip support, then optional threaded nested IRQ handling.
- GPIO/pinconf are tightly coupled: pinconf setters may call `sx150x_gpio_direction_output()`, and OSCIO is treated as output-only clock-level control rather than a normal GPIO line.
- Risks/study notes: `sx150x_pinconf_get()` visibly mishandles pull-up/pull-down reads because it tests `if (!ret)` after successful `regmap_read()`; pull-up/down setters do not clear the opposite bias bit in the same switch arm; the custom regmap layer is the key code path to understand before touching IRQ or pinconf logic.
