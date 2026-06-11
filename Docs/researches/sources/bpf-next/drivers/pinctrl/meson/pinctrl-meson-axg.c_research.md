# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-axg.c

Source group: `group-003011-5c6bd713a2a0`
Grouped report: `Docs/researches/groups/group-003011-5c6bd713a2a0_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-axg.c`
Purpose: SoC descriptor for Meson AXG, covering both `periphs` and `aobus` domains, built on the AXG pinmux backend.

Important symbols/configuration:
- Two pin inventories: `meson_axg_periphs_pins[]` and `meson_axg_aobus_pins[]`.
- Large static signal tables cover storage (`emmc/nand/nor/sdio`), SPI, multiple I2C/UART variants including AO UART, Ethernet, PWM, SPDIF, JTAG, PDM, MCLK, and several TDM buses.
- Two group tables: `meson_axg_periphs_groups[]` and `meson_axg_aobus_groups[]`, both using `GROUP(..., func)` / `GPIO_GROUP(...)`.
- Separate function tables for peripheral and AO domains.
- Separate `meson_bank[]` and `meson_pmx_bank[]` tables for GPIO and mux register layouts in each domain.
- Two `meson_pinctrl_data` instances:
  - `meson_axg_periphs_pinctrl_data`
  - `meson_axg_aobus_pinctrl_data` with `parse_dt = meson8_aobus_parse_dt_extra`
- OF matches: `amlogic,meson-axg-periphs-pinctrl` and `amlogic,meson-axg-aobus-pinctrl`.

Dependencies:
- `<dt-bindings/gpio/meson-axg-gpio.h>`.
- Shared Meson core plus `meson_axg_pmx_ops`.

Integration role:
- Bridges AXG DT compatibles into the generic probe path, while demonstrating dual-domain support unlike the single-domain C3/A1/T7 files.

Risks:
- Peripheral and AO domains use different register spaces and `parse_dt` handling; mixing domain data would break muxing.
- Dense alternate mappings for audio and Ethernet raise the usual descriptor-consistency risk.
- Some function names encode placement (`*_x`, `*_a`, `*_z`) while others encode bus identity; consumers must use the exported function/group strings exactly.

Study notes:
- Good reference for how AXG-style drivers model both main and always-on banks in one source file.
- Compare with `pinctrl-meson-g12a.c` to see how later SoCs extend the same structure and add drive-strength/AO quirks.
