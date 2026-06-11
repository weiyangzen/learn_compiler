# Research: sources/bpf-next/drivers/pinctrl/pinctrl-ocelot.c

Source group: `group-003021-14b590216d8c`
Grouped report: `Docs/researches/groups/group-003021-14b590216d8c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-ocelot.c`
- Purpose: unified pinctrl/gpio/IRQ driver for multiple Microsemi/Microchip switch SoCs. Most of the file is SoC-specific pin capability tables plus a shared register-level implementation.
- Important symbols: `struct ocelot_pinctrl`, `struct ocelot_pin_caps`, `struct ocelot_match_data`; mux helpers `ocelot_pinmux_set_mux()` and `lan966x_pinmux_set_mux()`; pinconf helpers `ocelot_hw_get_value()/set_value()`; GPIO/IRQ paths `ocelot_gpiochip_register()` and `ocelot_irq_handler()`.
- Configuration model: older families use 2-bit muxing via `ALT0/ALT1`; LAN966x/LAN969x/LAN9645x use up to 3 bits and can expose `a_functions[]` as extra mux slots. `stride` handles 32-pin register blocks; `altm_stride` depends on pin count or `n_alt_modes`.
- Dependencies/integration: built on Linux pinctrl, pinconf, gpiolib, irqchip, regmap, reset APIs; `of_match` selects per-SoC descriptors and optional extended pinconf MMIO resource 1. Compatible strings include `mscc,*-pinctrl` and `microchip,*-pinctrl`.
- Risks: mux register updates are explicitly racy because ALT bits are split across multiple registers; LAN9645x `gpio_request_enable()` is a no-op unlike other variants; pinconf support is partial and depends on `confops` plus presence of a second MMIO resource; the file’s correctness is table-driven, so datasheet mismatches would silently misroute functions.
- Study notes: focus on how `ocelot_pin_function_idx()` bridges function enums to per-pin tables, how `ocelot_create_group_func_map()` synthesizes pinctrl group membership from those tables, and how level IRQ re-triggering is handled with a workqueue in `ocelot_irq_unmask_level()`.
