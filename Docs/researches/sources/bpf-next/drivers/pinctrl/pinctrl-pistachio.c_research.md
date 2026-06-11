# Research: sources/bpf-next/drivers/pinctrl/pinctrl-pistachio.c

Source group: `group-003021-14b590216d8c`
Grouped report: `Docs/researches/groups/group-003021-14b590216d8c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-pistachio.c`
- Purpose: combined pinctrl/gpio/IRQ driver for the Pistachio SoC, covering MFIO pins, a few dedicated JTAG/reset pins, mux selection, pad configuration, GPIO banks, and chained GPIO interrupts.
- Important symbols: `struct pistachio_function` and `struct pistachio_pin_group`; mux handler `pistachio_pinmux_enable()`; pinconf handlers for Schmitt, pull state, slew, and drive strength; GPIO helpers `gpio_mask_writel()` and bank registration in `pistachio_gpio_register()`.
- Configuration model: most pins are one-pin groups. Simple pins have one fixed function; muxable pins carry up to three `mux_option[]` entries plus register/shift/mask metadata. Some functions also require a scenario selector in `PADS_SCENARIO_SELECT`, captured by `FUNCTION_SCENARIO(...)`.
- Dependencies/integration: uses generic pinctrl/gpiolib/irqchip with DT compatible `img,pistachio-system-pinctrl`. GPIO banks are discovered through child firmware nodes named `gpio0`..`gpio5`, each of which must expose `gpio-controller` and an IRQ.
- Risks: scenario handling in `pistachio_pinmux_enable()` compares `pf->scenarios[]` against the group selector index, which works only because group ordering currently mirrors MFIO pin numbering; GPIO registration is manual (`gpiochip_add_data()`/`gpiochip_remove()`), so partial-failure cleanup matters; pin muxing silently disables GPIO mode when a pin range exists.
- Study notes: the file’s structure is cleanly split into pad config registers, mux/scenario tables, then GPIO bank logic. For understanding behavior, start with `pistachio_groups[]` and `pistachio_functions[]`, then trace how `pistachio_pinmux_enable()` translates those tables into register writes.
