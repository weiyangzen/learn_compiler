# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-gxbb.c

Source group: `group-003011-5c6bd713a2a0`
Grouped report: `Docs/researches/groups/group-003011-5c6bd713a2a0_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-gxbb.c`
Purpose: Older Meson GXBB pinctrl descriptor using the Meson8 pinmux model rather than the AXG 4-bit-per-pin model.

Important symbols/configuration:
- Separate periphs and AO pin inventories.
- Groups are declared with `GROUP(name, reg, bit)` from `pinctrl-meson8-pmx.h` semantics, not AXG `GROUP(name, func)`.
- Peripherals include eMMC/NAND/NOR, SPI, SD card, SDIO, UART A/B/C, three I2C buses, Ethernet, several PWM outputs, HDMI HPD/DDC, TS input, I2S outputs, SPDIF out, and a generated clock output.
- AO domain includes AO UARTs, AO I2C, remote input, PWM AO, I2S AO, SPDIF AO, and CEC.
- `meson_gxbb_periphs_banks[]` / `meson_gxbb_aobus_banks[]` define GPIO register ranges with older `BANK(...)` layout.
- `meson_gxbb_*_pinctrl_data` use `meson8_pmx_ops`; AO domain also uses `meson8_aobus_parse_dt_extra`.

Dependencies:
- `<dt-bindings/gpio/meson-gxbb-gpio.h>`.
- Shared Meson core plus Meson8 pinmux backend from `pinctrl-meson8-pmx.h`.

Integration role:
- Represents the pre-AXG descriptor style in this subset; useful contrast against AXG-family files.

Risks:
- Because groups store raw register/bit positions, maintenance errors affect exact bit programming rather than just mux selector values.
- Some pin inventories skip `GPIODV_18` in the group list while it exists in the pin list; verify that omission is intentional and not a missing GPIO group.
- AO `GPIO_TEST_N` is used as an `i2s_out_ch67_ao` pin, so test-pin muxing can have non-obvious functional impact.

Study notes:
- The key difference from AXG files is the mux representation: explicit register/bit coordinates instead of per-bank function numbers.
- Read alongside `pinctrl-meson-gxl.c` to see the same older model extended to a close SoC variant.
