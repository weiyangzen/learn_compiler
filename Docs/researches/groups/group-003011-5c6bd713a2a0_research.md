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

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-amlogic-t7.c`
Purpose: AXG-style pinctrl description for Amlogic T7 peripheral banks, covering a much larger multimedia-oriented pin space than C3.

Important symbols/configuration:
- `t7_periphs_pins[]`: enumerates large bank set `B/C/X/W/D/E/Z/T/M/Y/H` plus `GPIO_TEST_N`.
- The `*_pins[]` definitions expose storage, UART/I2C/SPI, HDMI RX/TX, CEC, Ethernet, TS input, ISO7816, TDM/PDM/SPDIF, PCIe clock request, display timing, mic-mute, etc.
- `t7_periphs_groups[]` maps each signal to a mux selector using `GROUP(..., func)`.
- `*_groups[]` arrays aggregate group names into logical functions for pinctrl users.
- `t7_periphs_banks[]` defines IRQ and GPIO register layout with drive-strength support via `BANK_DS`.
- `t7_periphs_pmx_banks[]` defines AXG mux register offsets.
- `t7_periphs_pinctrl_data` selects `meson_axg_pmx_ops` and `meson_a1_parse_dt_extra`.
- DT binding is `amlogic,t7-periphs-pinctrl`.

Dependencies:
- Pin IDs from `<dt-bindings/gpio/amlogic,t7-periphs-pinctrl.h>`.
- Generic Meson core plus AXG mux layer.

Integration role:
- Supplies SoC-specific metadata to `meson_pinctrl_probe`; actual programming flows through shared Meson/AXG code.

Risks:
- Very high maintenance surface: many alternate placements for the same peripheral families and many bank-local function numbers.
- Visible table anomaly: `rtc_clk_out_pins[]` is listed under “Bank E func2” but maps `GPIOD_5`; this deserves hardware-manual cross-check.
- Naming consistency matters for DT consumers; e.g. `sck`/`sda` spellings are mixed across I2C declarations and must stay aligned with function/group names, not protocol terminology.

Study notes:
- Compared with smaller SoC files, T7 shows the same schema scaled up: per-pin arrays, per-group mux selector, per-function name lists, then bank/register metadata.
- Good file to study domain breadth of Meson pinctrl descriptions.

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

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-axg-pmx.c`
Purpose: Generic AXG-generation pinmux backend. It translates a selected group/function into register writes for SoCs that use 4-bit-per-pin continuous mux fields.

Important symbols/configuration:
- `meson_axg_pmx_get_bank()`: finds the mux bank containing a pin from `pc->data->pmx_data`.
- `meson_pmx_calc_reg_and_offset()`: converts pin index within a bank into register number and bit offset; each pin consumes 4 bits.
- `meson_axg_pmx_update_function()`: writes a 4-bit mux value through `regmap_update_bits()` to `pc->reg_mux`.
- `meson_axg_pmx_set_mux()`: pinctrl callback; extracts `struct meson_pmx_axg_data` from `group->data` and programs every pin in the group.
- `meson_axg_pmx_request_gpio()`: forces mux value `0` for GPIO mode.
- `meson_axg_pmx_ops`: exported `pinmux_ops` used by A1/AXG/G12A/C3/T7-style drivers.

Dependencies:
- Linux pinctrl core, `regmap`, and Meson shared structures from `pinctrl-meson.h` / `pinctrl-meson-axg-pmx.h`.
- Requires SoC descriptors to populate `pmx_data`, groups, and `reg_mux`.

Integration role:
- Shared implementation layer beneath the SoC table files in this subset. Their `GROUP(..., func)` macros feed the `func` value consumed here.

Risks:
- Assumes all AXG-family SoCs use the same 4-bit packed mux encoding and that bank `reg`/`offset` metadata is correct.
- `group->data` is cast directly to `struct meson_pmx_axg_data *`; malformed group definitions would fail silently or corrupt mux programming.
- No validation that `func` fits beyond masking to `0xf`; descriptor mistakes truncate rather than error.

Study notes:
- This is the key runtime file for understanding the AXG descriptor files: almost everything else is static data for these callbacks.
- GPIO mode is just mux selector `0`.

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-axg-pmx.h`
Purpose: Header defining the AXG pinmux data model and the macros used by SoC descriptor files to declare banks and groups.

Important symbols/configuration:
- `struct meson_pmx_bank`: per-bank mux register metadata (`first`, `last`, `reg`, `offset`).
- `struct meson_axg_pmx_data`: top-level list of AXG mux banks.
- `struct meson_pmx_axg_data`: per-group payload containing only the mux selector `func`.
- `BANK_PMX(...)`: convenience initializer for mux banks.
- `GROUP(grp, f)`: creates a `meson_pmx_group` backed by `grp_pins[]` and inline `meson_pmx_axg_data{ .func = f }`.
- `GPIO_GROUP(gpio)`: same pattern with mux selector `0` for GPIO mode.
- Declares `extern const struct pinmux_ops meson_axg_pmx_ops`.

Dependencies:
- Consumed by SoC descriptor C files and `pinctrl-meson-axg-pmx.c`.
- Relies on `ARRAY_SIZE` and `struct meson_pmx_group` coming from surrounding kernel headers / `pinctrl-meson.h`.

Integration role:
- This header is the schema layer for the AXG-generation drivers in this subset. Most SoC files are mostly repeated use of these macros.

Risks:
- Macro-based inline compound literals make definitions concise but hide type coupling; misuse can compile yet mis-describe hardware.
- `GROUP()` hardwires the convention that a symbol `foo` must have matching `foo_pins[]`; naming errors surface only at compile time.

Study notes:
- Reading this header first makes the large SoC files much easier to parse.
- The distinction from older Meson8-style drivers is that AXG groups store a 4-bit function number, not bank/register/bit tuples.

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
