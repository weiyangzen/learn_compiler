# Research: sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-ma35.c

Source group: `group-003014-f748f94f3aab`
Grouped report: `Docs/researches/groups/group-003014-f748f94f3aab_research.md`

## `sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-ma35.c`
- Shared MA35 pinctrl/GPIO/IRQ implementation. It provides Linux pinctrl ops, mux programming through a syscon regmap, per-bank GPIO chips, GPIO IRQ demuxing, generic pinconf support, and DT parsing for Nuvoton MA35-family SoCs.
- Important data structures are `struct ma35_pin_setting` (one pin’s mux register info plus configs), `struct ma35_pin_bank` (one GPIO bank’s MMIO/clock/IRQ/gpiochip state), `struct ma35_pin_ctrl`, and `struct ma35_pinctrl`. Important APIs are `ma35_pinctrl_probe()`, `ma35_pinctrl_probe_dt()`, `ma35_pinmux_set_mux()`, `ma35_gpiolib_register()`, and the `ma35_pinconf_*` helpers.
- DT integration is dynamic rather than hard-coded. Function nodes are read from the pinctrl device tree, each group node carries `nuvoton,pins` triples, and `pinconf_generic_parse_dt_config()` supplies per-pin generic configs. `get_pin_num()` from the SoC info translates mux register coordinates back to global pin numbers.
- GPIO and IRQ integration is substantial. `ma35_gpio_core_to_request()` forces a requested GPIO back to mux value 0 in the MFP syscon, direction/data helpers operate on bank-local MMIO, and `ma35_gpio_irqchip` exposes per-pin interrupts using a chained parent IRQ per bank.
- Dependencies include `syscon`/`regmap`, generic pinconf parsing, gpiolib IRQ-chip helpers, clock APIs, OF/fwnode iteration, and the SoC descriptor contract from `pinctrl-ma35.h`.
- Visible risks: `ma35_pinconf_set_output()` ignores its `out` argument and always programs output mode. `ma35_irq_irqtype()` treats level and edge types the same and always installs `handle_edge_irq`, so level-trigger semantics look wrong. `ma35_pinctrl_parse_functions()` uses a `static` `grp_index`, which is unsafe across multiple probes/instances. `ma35_pinctrl_get_soc_data()` increments bank index without checking `MA35_GPIO_BANK_MAX`. Many register read-modify-write paths are unlocked, so concurrent pinconf/GPIO activity could race.
