# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-amlogic-c3.c

Source group: `group-003011-5c6bd713a2a0`
Grouped report: `Docs/researches/groups/group-003011-5c6bd713a2a0_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-amlogic-c3.c`
Purpose: SoC-specific, table-driven pinctrl/GPIO description for the Amlogic C3 peripheral banks. It does not implement mux logic itself; it feeds generic Meson pinctrl core and AXG-style pinmux ops with C3 pin, function, bank, and DT match data.

Important symbols/configuration:
- `c3_periphs_pins[]`: full pin inventory for banks `E/B/C/X/D/A` plus `GPIO_TEST_N`.
- Hundreds of one-pin `*_pins[]` arrays encode muxable signals; `c3_periphs_groups[]` turns them into `meson_pmx_group` entries with a mux selector via `GROUP(name, func)`.
- `gpio_periphs_groups[]` and the many `*_groups[]` function arrays define user-visible pinmux functions such as `uart_*`, `i2c*`, `pwm_*`, `emmc`, `nand`, `spif`, `spi_*`, `lcd`, `tdm`, `pdm`.
- `c3_periphs_banks[]`: GPIO register layout and IRQ ranges via `BANK_DS`, including drive-strength registers.
- `c3_periphs_pmx_banks[]`: AXG-style mux register windows per bank.
- `c3_periphs_pinctrl_data`: binds all tables together and selects `meson_axg_pmx_ops` plus `meson_a1_parse_dt_extra`.
- OF integration is via compatible `amlogic,c3-periphs-pinctrl` and `meson_pinctrl_probe`.

Dependencies:
- DT pin IDs from `<dt-bindings/gpio/amlogic-c3-gpio.h>`.
- Generic data structures/helpers from `pinctrl-meson.h`.
- AXG pinmux macros/ops from `pinctrl-meson-axg-pmx.h`.

Integration role:
- Pure descriptor layer for Linux pinctrl: DT consumers select function/group names; generic Meson core uses these tables to program mux, GPIO, pull, direction, input/output, and drive-strength registers.

Risks:
- Extremely table-heavy; correctness depends on name, pin, mux-function number, and bank register alignment all matching hardware docs.
- Reused signal families across many banks (`uart`, `i2c`, `pwm`, `clk12_24`) increase risk of silent copy/paste drift.
- `parse_dt = &meson_a1_parse_dt_extra` is cross-SoC reuse; safe only if C3 register topology matches that helper’s assumptions.

Study notes:
- Read this with `pinctrl-meson-axg-pmx.[ch]`: the numeric `func` in each `GROUP()` becomes the 4-bit mux value written per pin.
- The important abstraction layers are pins -> groups -> functions -> banks -> `meson_pinctrl_data`.
