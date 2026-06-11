## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-s4.c`
- SoC description file for Meson S4 peripheral-bank pinctrl: it enumerates pins, one-pin mux groups, function-to-group lists, bank register layouts, DT match data, and the platform driver binding to `meson_pinctrl_probe()`.
- Important symbols are the large `meson_s4_periphs_pins[]`, `meson_s4_periphs_groups[]`, `meson_s4_periphs_functions[]`, `meson_s4_periphs_banks[]`, and `meson_s4_periphs_pmx_banks[]`; `BANK_DS()` entries show that S4 drive-strength bits live in the same GPIO register block and `parse_dt = &meson_a1_parse_dt_extra` makes pull/pullen/ds share `reg_gpio`.
- Integration is entirely table-driven through Meson core helpers/macros from `pinctrl-meson.h` and `pinctrl-meson-axg-pmx.h`. Visible risks: `i2c2_groups[]` contains `"i2c2_scl_h1l,"` which does not match any defined group name, and `gen_clk_d` exists as a group but is missing from `gen_clk_groups[]`, making that mux path unreachable through the exported function list.

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson.c`
- Meson common core implementing pinctrl ops, pinconf ops, GPIO chip registration, DT resource parsing, and shared probe logic for multiple Meson SoCs.
- Key logic: `meson_get_bank()` resolves pin-to-bank, `meson_calc_reg_and_bit()` derives register/bit position using `meson_bit_strides[]`, pinconf setters/getters manipulate `reg_pull`, `reg_pullen`, `reg_gpio`, and optional `reg_ds`, and `meson_pinctrl_parse_dt()` maps named MMIO regions (`mux`, `gpio`, `pull`, `pull-enable`, `ds`).
- Integration role is the reusable backend for SoC tables. Risks/study notes: `meson_pinconf_group_set()` ignores return values from `meson_pinconf_set()` inside its loop, `meson_gpio_get()` ignores the `regmap_read()` return code, and `meson_map_resource()` does not check `of_property_match_string()` before using the returned index.

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson.h`
- Shared Meson pinctrl ABI header defining the data model consumed by SoC description files and common/core pinmux implementations.
- Important types are `meson_pmx_group`, `meson_pmx_func`, `meson_reg_desc`, `meson_bank`, `meson_pinctrl_data`, and `meson_pinctrl`; macros `FUNCTION()`, `BANK_DS()`, `BANK()`, and `MESON_PIN()` are the main table-construction helpers.
- Dependencies/integration: all Meson SoC files populate `meson_pinctrl_data` with these structures and pass it to `meson_pinctrl_probe()`. Visible documentation risk: the comment above `struct meson_pmx_group` still describes fields (`is_gpio`, `reg`, `bit`, `domain`) that no longer exist in the struct.

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson8-pmx.c`
- First-generation Meson pinmux engine: enables one mux bit per group and disables competing groups for shared pins, leaving GPIO mode when no mux group is active.
- Important functions are `meson8_pmx_disable_other_groups()`, `meson8_pmx_set_mux()`, and `meson8_pmx_request_gpio()`; the code expects each `meson_pmx_group.data` to point to a `meson8_pmx_data` descriptor carrying `is_gpio/reg/bit`.
- Integration role is the `pinmux_ops` backend (`meson8_pmx_ops`) used by Meson8/Meson8b-style SoC tables. Risk: the disable path performs unchecked `regmap_update_bits()` calls in a `void` helper, so mux-clear failures are silently ignored.

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson8-pmx.h`
- Small helper header for the first-generation Meson pinmux format.
- `struct meson8_pmx_data` carries the mux register/bit metadata; `GROUP()` and `GPIO_GROUP()` build `meson_pmx_group` entries with embedded compound-literal metadata and GPIO sentinel entries (`is_gpio = true`).
- Integration note: this header is what makes the large Meson8/Meson8b tables compact; the `.data` field is the bridge consumed by `pinctrl-meson8-pmx.c`.

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson8.c`
- SoC table file for Meson8/Meson8m2, split into cbus and always-on bus domains, with pin lists, mux groups, function lists, bank register layout, DT matches, and a built-in platform driver.
- Important configuration is the dual `meson8_cbus_pinctrl_data` / `meson8_aobus_pinctrl_data`; the AO domain uses `parse_dt = &meson8_aobus_parse_dt_extra`, meaning pull-enable aliases pull registers there.
- Integration is through `meson8_pmx_ops` plus the common Meson core. Visible risks: `i2s_groups[]` contains names like `"i2s_out_ch23_pins"` instead of group names like `i2s_out_ch23`, which would break function-group resolution, and the same cbus table advertises several groups explicitly noted as Meson8m2-only.

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson8b.c`
- SoC table file for Meson8b, again split into cbus and aobus domains, but with different sparse pin numbering, an undocumented DIF bank, and its own mux/function inventory.
- Key symbols are `meson8b_cbus_groups[]`, `meson8b_aobus_groups[]`, the corresponding function arrays, and bank tables such as split X/Y/DV ranges (`"X0..11"`, `"X16..21"`, etc.) that encode discontinuous numbering into separate bank descriptors.
- Integration uses the same `meson8_pmx_ops` and common Meson probe path. Study note: comments explicitly mark `GPIO_BSD_EN`, `GPIO_TEST_N`, and the DIF bank as not covered by the public datasheet, so these tables rely on implementation knowledge not explained further in this file.

## `sources/bpf-next/drivers/pinctrl/microchip/Kconfig`
- Adds two Microchip pinctrl build options: `PINCTRL_PIC64GX` and `PINCTRL_POLARFIRE_SOC`.
- `PINCTRL_PIC64GX` selects `GENERIC_PINCONF` and `REGMAP_MMIO`; `PINCTRL_POLARFIRE_SOC` selects `GENERIC_PINCTRL`. Both depend on `OF` and either the Microchip architecture or `COMPILE_TEST`.
- Integration role is straightforward feature gating for the driver objects built in the sibling `Makefile`.

## `sources/bpf-next/drivers/pinctrl/microchip/Makefile`
- Build map for the Microchip pinctrl directory.
- `CONFIG_PINCTRL_PIC64GX` builds `pinctrl-pic64gx-gpio2.o`; `CONFIG_PINCTRL_POLARFIRE_SOC` builds both `pinctrl-mpfs-iomux0.o` and `pinctrl-mpfs-mssio.o`.
- Study note: Polarfire support is intentionally split between an IOMUX selector block and an MSSIO pin-config block.

## `sources/bpf-next/drivers/pinctrl/microchip/pinctrl-mpfs-iomux0.c`
- Simple Polarfire SoC IOMUX0 driver: each of 14 logical pads can be routed either to MSSIO or to fabric by toggling one bit in syscon register `0x200`.
- Important symbols are `MPFS_IOMUX0_GROUP()`/`MPFS_IOMUX0_FUNCTION()`, `mpfs_iomux0_pin_groups[]`, `mpfs_iomux0_functions[]`, and `mpfs_iomux0_pinmux_set_mux()` which uses `regmap_assign_bits()` to write the shared register.
- Integration uses the parent device’s syscon regmap via `device_node_to_regmap()`. Visible bug: `mpfs_iomux0_probe()` logs an error if `device_node_to_regmap()` fails but does not return, so the driver can proceed with an `ERR_PTR` regmap.

## `sources/bpf-next/drivers/pinctrl/microchip/pinctrl-mpfs-mssio.c`
- Full Polarfire MSSIO pinctrl/pinconf driver covering pad mux, per-pin electrical config, and bank voltage selection through a second sysreg regmap.
- Important pieces: function name table `mpfs_pinctrl_function_names[]`; register translation helpers for IOMUX and IOCFG; pinconf support for bias, drive strength, Schmitt input, low-power bits, power source, and custom DT params `microchip,clamp-diode` / `microchip,ibufmd`; `PIN_CONFIG_POWER_SOURCE` maps to bank-wide voltage control registers.
- Integration role is broader than the IOMUX0 driver: it uses generic pinctrl/pinmux helpers, `syscon_regmap_lookup_by_compatible("microchip,mpfs-sysreg-scb")`, and custom pinconf params. Risks: `pinconf_set()` writes a freshly generated IOCFG value rather than merging with current state, so unspecified bits get cleared; the mutex is initialized but unused; bank-voltage changes are bank-wide even when requested per pin/group.

## `sources/bpf-next/drivers/pinctrl/microchip/pinctrl-pic64gx-gpio2.c`
- PIC64GX GPIO2 pinctrl driver for a single mux register where groups switch between GPIO mode and one peripheral function.
- Important symbols: one-register regmap config, `PIC64GX_PINCTRL_GROUP()` which emits paired `gpio_*` and peripheral groups over the same pin set, and `pic64gx_gpio2_functions[]` which exposes `gpio`, `mdio0`, `mdio1`, `spi0`, `can0`, `pcie`, `qspi`, `uart3`, `uart4`, `can1`, and `uart2`.
- Integration is minimal: no pinconf or GPIO chip, only pinctrl/pinmux registration over an MMIO resource. Study note: `set_mux()` blindly applies the selected group’s mask/setting; correctness depends on the pinctrl core only offering function-compatible groups.

## `sources/bpf-next/drivers/pinctrl/mvebu/Kconfig`
- Defines the shared `PINCTRL_MVEBU` umbrella and per-SoC enable flags for Marvell pinctrl drivers.
- Most SoC options just select `PINCTRL_MVEBU`; `PINCTRL_ARMADA_37XX` is separate and selects `GENERIC_PINCONF`, `MFD_SYSCON`, `PINCONF`, and `PINMUX`, reflecting its custom standalone implementation.
- Integration role: feature matrix for the `mvebu` directory and a hint that Armada 37xx does not use exactly the same lightweight core path as earlier MPP-based chips.

## `sources/bpf-next/drivers/pinctrl/mvebu/Makefile`
- Build map for Marvell pinctrl drivers.
- `pinctrl-mvebu.o` is the common core for `CONFIG_PINCTRL_MVEBU`; individual SoC object files are added by their config symbols, with Armada 37xx as its own object alongside the simpler table-driven variants.
- Study note: this matches the Kconfig split between the common MPP-based drivers and the standalone Armada 37xx implementation.

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-ac5.c`
- AC5 SoC description file using the shared mvebu MPP core: it defines MPP 0..45 modes, one MMIO controller block, a single GPIO range of 46 pins, and a built-in platform driver.
- Important symbols are `ac5_mpp_modes[]`, `ac5_mpp_controls[]`, `ac5_mpp_gpio_ranges[]`, and the probe routine that fills `mvebu_pinctrl_soc_info` then calls `mvebu_pinctrl_simple_mmio_probe()`.
- Integration is purely data-driven through `pinctrl-mvebu.h`. Study note: function coverage includes SDIO, NAND, SPI, multiple UARTs, I2C, PTP, syncE, LEDs, and Ethernet MDIO paths on shared pins.

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-370.c`
- Armada 370 MPP description file for the common mvebu core, enumerating mode options for pins 0..65 and the associated GPIO ranges.
- Important symbols are `mv88f6710_mpp_modes[]`, `mv88f6710_mpp_controls[]`, and `mv88f6710_mpp_gpio_ranges[]`; the table mixes `gpio` and `gpo` entries, plus peripherals such as GE, UART, I2C, SD, SATA, SPI, TDM, and audio.
- Integration is the same probe pattern as AC5. Study note: `soc->nmodes = ARRAY_SIZE(mv88f6710_mpp_modes)` matches the control span here, so the description is internally consistent.

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-375.c`
- Armada 375 MPP description file using the shared mvebu core, with a dense mix of NAND, SPI, SD, Ethernet, LED, PTP, UART, SATA, PCIe, and device-bus muxing.
- Key data are `mv88f6720_mpp_modes[]`, `mv88f6720_mpp_controls[]`, and the three GPIO ranges totaling 67 GPIOs.
- Visible risk: the control descriptor is `MPP_FUNC_CTRL(0, 69, ...)` while the mode table shown only defines up to `MPP_MODE(66, ...)` and probe uses `ARRAY_SIZE(mv88f6720_mpp_modes)`, so the control span and mode table appear inconsistent in this file.

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-37xx.c`
- Standalone Armada 37xx driver implementing pinctrl, GPIO, GPIO IRQs, and suspend/resume handling for two pin blocks (`GPIO1` north bridge and `GPIO2` south bridge).
- Important runtime structures are `armada_37xx_pin_group` (supports split ranges and up to three mux values/functions), `armada_37xx_pmx_func`, and `armada_37xx_pm_state`; the driver synthesizes function/group relationships at probe time with `armada_37xx_fill_group()` and `armada_37xx_fill_func()`.
- Integration role is broader than other mvebu files: resource 0 is a regmap for mux/GPIO registers, resource 1 is raw MMIO for IRQ registers, GPIO child fwnode is discovered dynamically, and the driver registers a chained IRQ chip plus NOIRQ suspend/resume hooks that restore mux state and re-sync both-edge IRQ polarity. Risks: pinconf group ops are stubs returning `-ENOTSUPP`, and function allocation assumes unique function count will not exceed pin count.

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-38x.c`
- Armada 38x MPP description file for the mvebu core, with variant-gated function availability for 88F6810/6820/6828.
- Important symbols are the variant bitmask enum (`V_88F6810`, `V_88F6820`, `V_88F6828`), the `MPP_VAR_FUNCTION()` entries in `armada_38x_mpp_modes[]`, and probe-time `soc->variant = (unsigned)device_get_match_data(&pdev->dev) & 0xff`.
- Integration is the normal simple-MMIO mvebu path. Study note: this file is the clearest example of one mode table being reused across multiple SoC variants, with per-function visibility filtered by variant flags rather than separate tables.
