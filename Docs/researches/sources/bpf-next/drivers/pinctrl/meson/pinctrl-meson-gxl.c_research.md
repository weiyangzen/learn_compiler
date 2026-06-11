# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-gxl.c

Source group: `group-003011-5c6bd713a2a0`
Grouped report: `Docs/researches/groups/group-003011-5c6bd713a2a0_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-gxl.c`
Purpose: Meson GXL pinctrl descriptor, still using the older Meson8-style mux backend but with GXL-specific banks and functions.

Important symbols/configuration:
- Separate periphs and AO pin inventories.
- Peripherals cover eMMC/NAND/NOR, SPI on `GPIOX`, SD card, SDIO, UART A/B/C, four I2C buses (`i2c_d` on `GPIOX`), Ethernet, PWM A-F, HDMI HPD/DDC, I2S outputs, SPDIF out, Ethernet LEDs, and TS input variants.
- AO domain covers AO UARTs, AO I2C/slave, remote input, PWM AO, AO I2S, SPDIF AO, CEC.
- Group declarations use Meson8-style `GROUP(name, reg, bit)` rather than AXG `func`.
- `meson_gxl_*_banks[]` use `BANK(...)`; AO side uses `meson8_aobus_parse_dt_extra`.
- Compatible strings split periphs and aobus.

Dependencies:
- `<dt-bindings/gpio/meson-gxl-gpio.h>`.
- Meson core plus `meson8_pmx_ops` / `pinctrl-meson8-pmx.h`.

Integration role:
- Variant of the GXBB-style driver with expanded HDMI/audio/TSIN and an extra `i2c_d` function on the peripheral side.

Risks:
- Same older-backend risk as GXBB: raw register/bit mappings are easy to mis-key.
- Group list again omits `GPIODV_18` from `GPIO_GROUP(...)` while functions reference nearby `dv18/dv19`; that gap is worth verifying against hardware docs.
- Multiple mutually exclusive TS input routings (`H` vs `Z`) and AO UART aliases (`uart_tx_ao_b_0` vs `uart_tx_ao_b`) make naming correctness important for DT consumers.

Study notes:
- Best read as a Meson8-style counterpart to the AXG/G12A family files.
- The structural pattern is still pins -> groups -> functions -> banks -> `meson_pinctrl_data`, but the mux backend contract is different.
