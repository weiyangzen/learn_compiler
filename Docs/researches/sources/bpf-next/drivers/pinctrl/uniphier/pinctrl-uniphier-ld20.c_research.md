# Research: sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-ld20.c

Source group: `group-003068-bc99b8ebc9d5`
Grouped report: `Docs/researches/groups/group-003068-bc99b8ebc9d5_research.md`

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-ld20.c`

- Purpose: LD20 SoC-specific pinctrl data for a richer mux matrix than LD11, including more audio paths, four USB ports, RGMII/RMII Ethernet, SD, and more SPI variants.
- Important symbols/configuration: `uniphier_ld20_pins[]` heavily uses `UNIPHIER_PIN_DRV_3BIT` for many pins, enabling the core’s 3-bit drive-strength handling; `uniphier_ld20_groups[]` includes both peripheral groups and three GPIO ranges; `uniphier_ld20_pindata` sets `.caps = UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL`.
- Dependencies: same shared core path as other SoCs; the per-pin drive/pull/input-enable data is consumed by core helpers like `uniphier_conf_get_drvctrl_data()` and `uniphier_conf_pin_input_enable()`.
- Integration role: maps `compatible = "socionext,uniphier-ld20-pinctrl"` to a fully populated `socdata` object; function tables such as `aout1_groups`, `ether_rgmii_groups`, `spi{0,1,2,3}_groups` determine which named DT mux functions the core exposes.
- GPIO behavior: `uniphier_ld20_get_gpio_muxval()` matches LD11’s IRQ alias policy, again using mux `13` for offsets `132/135`, `14` for offsets `120-143`, and `15` otherwise.
- Risks/study notes: many groups share pins with different muxvals (`aout1` vs `aout1b`, `hscin*`, `ether_rgmii` vs `ether_rmii`), so conflicts are table-driven and easy to regress. This file is a good example of the core’s expectation that pin numbers, muxvals, and function-group name strings all stay manually synchronized.
