# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-a1.c

Source group: `group-003011-5c6bd713a2a0`
Grouped report: `Docs/researches/groups/group-003011-5c6bd713a2a0_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-a1.c`
Purpose: Amlogic Meson A1 peripheral-bank pinctrl/GPIO descriptor using the AXG second-generation mux model.

Important symbols/configuration:
- `meson_a1_periphs_pins[]`: pin inventory for `P/B/X/F/A`.
- Signal tables cover PSRAM, SD card on two banks, SPI flash, multiple I2C instances, UARTs, PWM/PWM Hi-Z variants, TDM/PDM audio, SPI-A, JTAG, remote input/output, SPDIF input, SWD, clocks, test outputs, and mute lines.
- `meson_a1_periphs_groups[]`: mux groups with explicit function number per bank function slot.
- `meson_a1_periphs_functions[]`: exported pinctrl functions composed from `*_groups[]`.
- `meson_a1_periphs_banks[]` and `meson_a1_periphs_pmx_banks[]`: GPIO register/IRQ layout plus AXG mux register windows.
- `meson_a1_periphs_pinctrl_data`: central descriptor using `meson_axg_pmx_ops` and `meson_a1_parse_dt_extra`.
- Compatible string: `amlogic,meson-a1-periphs-pinctrl`.

Dependencies:
- `<dt-bindings/gpio/meson-a1-gpio.h>`.
- Meson core and AXG mux helper macros/ops.

Integration role:
- Table layer between DT function/group names and the generic Meson pinctrl driver.
- Notable because later SoCs in this subset reuse `meson_a1_parse_dt_extra`, so this file is also a reference point for shared AO/periphs parsing assumptions.

Risks:
- Several function families intentionally overlap heavily on the same pins; table mistakes would be hard to detect until runtime.
- Naming is mostly systematic, but there are visible typos such as `pmw_a_hiz_f6_pins`; harmless if references stay consistent, but they make maintenance harder.
- `clk25_groups[]` contains `"clk_25"` while the group defined is `clk25`; if unchanged in the real tree, that string mismatch would break function-to-group lookup.

Study notes:
- This file is a clean example of the descriptor format expected by `pinctrl-meson-axg-pmx`.
- Watch how GPIO mode is represented implicitly by `GPIO_GROUP(...)` entries using mux value `0`.
