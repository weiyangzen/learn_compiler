# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-g12a.c

Source group: `group-003011-5c6bd713a2a0`
Grouped report: `Docs/researches/groups/group-003011-5c6bd713a2a0_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-g12a.c`
Purpose: Meson G12A pinctrl descriptor for both peripheral and AO domains, using AXG-style mux programming with G12A-specific bank layouts and an AO parsing quirk.

Important symbols/configuration:
- Two pin inventories: `meson_g12a_periphs_pins[]` and `meson_g12a_aobus_pins[]`; AO domain includes `GPIOE_0..2`.
- Peripheral tables cover storage, SDIO/SD card, SPI, I2C, UART, ISO7816, Ethernet, PWM, CEC-on-H, JTAG, BT565, TS input, HDMI TX pins, PDM, SPDIF, MCLK/TDM, PCIe clock request.
- AO tables cover AO UART/I2C/IR/PWM/JTAG/CEC/TSIN_AO/SPDIF/TDM/MCLK.
- `meson_g12a_periphs_banks[]` and `meson_g12a_aobus_banks[]` use `BANK_DS`; periphs IRQ ranges come from `<dt-bindings/interrupt-controller/amlogic,meson-g12a-gpio-intc.h>`.
- `meson_g12a_aobus_pmx_banks[]` models `GPIOE` as an AO mux bank with offset `16`.
- `meson_g12a_aobus_parse_dt_extra()` sets `pc->reg_pull` and `pc->reg_pullen` to `pc->reg_gpio`, documenting an AO register-layout special case.
- Separate `meson_pinctrl_data` instances for periphs and aobus, both using `meson_axg_pmx_ops`.

Dependencies:
- GPIO and GPIO interrupt DT bindings.
- Meson core and AXG pinmux backend.

Integration role:
- A later AXG-family example with explicit AO-bank register quirks and mixed AO/GPIOE handling.

Risks:
- AO `GPIOE` sharing the AO bank is non-obvious; wrong bank or offset metadata would affect pull/mux programming.
- `sdio_groups[]` includes `"sdio_dummy"` but no such group is visible in the provided file; if not defined elsewhere/generated, that is a concrete lookup mismatch risk.
- The file has many overlapping multimedia/audio assignments across `Z/X/C/H/A`; descriptor drift would be hard to diagnose.

Study notes:
- `meson_g12a_aobus_parse_dt_extra()` is the most important non-table logic in the SoC files here.
- Compare the AO handling here with AXG and A1/C3/T7 to understand when `parse_dt` customization is needed.
