## `sources/bpf-next/drivers/regulator/max8997-regulator.c`
- Purpose: regulator driver for MAX8997/MAX8966 PMICs, exposing LDOs, BUCKs, 32KHz outputs, SAFEOUT rails, and charger/current-limit controls through the Linux regulator framework.
- Important symbols/config: `struct max8997_data` caches GPIO-DVS state and suspend snapshots; `reg_voltage_map[]` and `safeoutvolt[]` define selector mappings; `max8997_get_enable_register()` / `max8997_get_voltage_register()` centralize register layout; DT properties include `max8997,pmic-buck{1,2,5}-uses-gpio-dvs`, `...default-dvs-idx`, `...buck{1,2,5}-dvs-voltage`, and `...ignore-gpiodvs-side-effect`.
- Dependencies/integration: depends on the MAX8997 MFD (`max8997_dev`, `max8997_read_reg/update_reg/write_reg`), GPIO descriptors for BUCK1/2/5 DVS pins, and regulator OF helpers; probe preprograms DVS slots, configures ramping, then registers only the regulators listed in platform/DT data.
- Risks/study notes: GPIO-DVS handling is the core complexity, especially `max8997_assess_side_effect()` and `max8997_set_voltage_buck()` which trade requested voltage against collateral changes on other bucks; the driver mutates the global `regulators[]` descriptors at probe time (`n_voltages`, `volt_table`), assumes DT always supplies buck voltage arrays even without GPIO-DVS, and ignores some init-time `max8997_update_reg()` return values.

## `sources/bpf-next/drivers/regulator/max8998.c`
- Purpose: regulator driver for MAX8998 and LP3974 PMICs, covering LDOs, BUCKs, charger current control, always-on/fixed-voltage outputs, and optional GPIO-based dynamic voltage selection for BUCK1/2.
- Important symbols/config: `struct max8998_data` stores preloaded BUCK voltage slots and GPIOs; `max8998_get_enable_register()` and `max8998_get_voltage_register()` encode the chip’s packed register map; `charger_current_table[]` backs charger current selection; DT properties include `max8998,pmic-buck-voltage-lock`, default DVS indices, and `...buck{1,2}-dvs-voltage`.
- Dependencies/integration: depends on MAX8998 MFD I2C helpers and regulator core helpers (`regulator_list_voltage_linear`, `regulator_map_voltage_linear`); probe optionally requests GPIOs, preloads BUCK DVS tables, and registers regulators indexed from `MAX8998_LDO2`.
- Risks/study notes: GPIO DVS is less general than MAX8997 and can rewrite alternate voltage slots on demand; `max8998_set_voltage_buck_sel()` is worth close study because BUCK1 rotates spare slots while BUCK2 reuses the current slot logic differently. Visible copy/paste issues exist in GPIO consumer naming (`buck1_gpio1` renamed for SET2 and SET3), and probe/DT code relies on mutable slot state rather than strict hardware readback.

## `sources/bpf-next/drivers/regulator/mc13783-regulator.c`
- Purpose: Freescale MC13783 regulator driver built on the shared MC13xxx core, covering switchers, configurable linear regulators, fixed regulators, GPIO-like outputs, and SPI-controlled power gates.
- Important symbols/config: the large `MC13783_REG_*` bitfield block defines the ABI between regulator IDs and PMIC register layout; voltage selector tables (`mc13783_sw1x_val`, `mc13783_vgen_val`, etc.) encode exact selector semantics; `mc13783_powermisc_rmw()` preserves inverted PWGT state.
- Dependencies/integration: relies on `mc13xxx.h` macros to build `mc13783_regulators[]`, and on the generic `mc13xxx_regulator_ops` / `mc13xxx_fixed_regulator_ops`; probe consumes either DT-parsed or platform regulator init data and registers only requested regulators.
- Risks/study notes: the custom GPO ops are not simple enable bits because PWGT enable polarity is inverted and shadowed in `powermisc_pwgt_state`; the `MC13783_GPO_DEFINE` entries for GPO2/3/4 all use node name `gpo1`, which looks like a DT matching bug, and probe error reporting uses `mc13783_regulators[i]` instead of the selected `id`.

## `sources/bpf-next/drivers/regulator/mc13892-regulator.c`
- Purpose: Freescale MC13892 regulator driver, again on the MC13xxx core, with extra handling for buck “HI” range selection, VCAM mode switching, GPO/power-gate polarity, and silicon-revision-dependent auto mode setup.
- Important symbols/config: `MC13892_SWITCHERS*` defines buck selector and `HI` bit packing; `MC13892_SWxHI_SEL_OFFSET` maps high-range voltages onto table indices; `mc13892_sw_regulator_get_voltage_sel()` / `_set_voltage_sel()` translate between regulator framework selectors and split SWxVSEL/HI hardware encoding.
- Dependencies/integration: built from `mc13892_regulators[]` via `MC13xxx_*` macros; probe reads `MC13892_REVISION`, enables auto switcher mode for specific silicon (`0x45d0`), patches VCAM ops to add `set_mode/get_mode`, then registers DT/platform-selected regulators.
- Risks/study notes: like MC13783, power gates require shadow-state handling. The VCAM ops patch mutates a static/global descriptor at probe time, which is simple but not per-device isolated. The switcher selector path is the key study area because selectors above 1.375 V are represented by a lower raw selector plus the `HI` bit.

## `sources/bpf-next/drivers/regulator/mc13xxx-regulator-core.c`
- Purpose: shared regulator-core helpers for MC13xxx-family PMIC drivers, providing generic enable/disable/selector ops, fixed-voltage validation, and OF regulator parsing.
- Important symbols/config: `mc13xxx_regulator_enable/disable/is_enabled`, `mc13xxx_regulator_set_voltage_sel`, and `mc13xxx_regulator_get_voltage` are the common implementation used by family-specific descriptor tables; DT helpers are `mc13xxx_get_num_regulators_dt()` and `mc13xxx_parse_regulators_dt()`.
- Dependencies/integration: depends on the MFD-level `mc13xxx_reg_read/reg_rmw`, plus regulator OF helpers; family drivers provide `struct mc13xxx_regulator` tables and plug these ops into descriptors built with `mc13xxx.h`.
- Risks/study notes: `mc13xxx_regulator_get_voltage()` uses `BUG_ON(val >= n_voltages)`, so malformed tables or register contents can turn into a hard failure rather than graceful error handling. DT parsing updates `priv->num_regulators` to the parsed count, so later loops rely on that side effect.

## `sources/bpf-next/drivers/regulator/mc13xxx.h`
- Purpose: shared private header describing MC13xxx regulator metadata, probe-private state, and descriptor-construction macros for family drivers.
- Important symbols/config: `struct mc13xxx_regulator` extends `regulator_desc` with raw register metadata (`reg`, `enable_bit`, `vsel_reg`, `vsel_shift`, `vsel_mask`); `struct mc13xxx_regulator_priv` stores the parent MFD pointer, PWGT shadow state, and flexible array of registered `rdev`s; `MC13xxx_DEFINE`, `MC13xxx_FIXED_DEFINE`, and `MC13xxx_GPO_DEFINE` generate descriptor entries from naming conventions.
- Dependencies/integration: included by MC13783/MC13892 drivers and the shared core; the macros assume enum names, register names, and bitfield macros follow a strict prefix-based pattern.
- Risks/study notes: the macro layer is compact but brittle. Small naming inconsistencies in family-specific register macros or enum IDs will silently produce wrong descriptors, so this header is central when auditing descriptor-generation bugs.

## `sources/bpf-next/drivers/regulator/mcp16502.c`
- Purpose: I2C/regmap-based regulator driver for the Microchip MCP16502 PMIC, modeling four bucks and two LDOs across multiple PMIC power states (Active, Low-power, Hibernate).
- Important symbols/config: `MCP16502_REG_BASE()` and `mcp16502_get_state_reg()` abstract the chip’s per-regulator/per-mode register layout; buck/LDO descriptors are created with `MCP16502_REGULATOR`; regulator modes map to PMIC-specific FPWM vs auto-PFM bits and suspend-state register banks.
- Dependencies/integration: uses generic regmap regulator helpers for voltage/enable/ramp handling, an optional `lpm` GPIO to move the PMIC between Active and LPM/Hibernate, standard OF regulator matching, and system suspend callbacks to flip the GPIO in `NOIRQ` sleep stages.
- Risks/study notes: this driver distinguishes regulator operating mode from PMIC global mode; suspend APIs write alternate register banks based on `pm_suspend_target_state`. The code assumes a single linear range per regulator when calculating transition time, and the global `pm_suspend_target_state` dependency is worth noting when reading suspend behavior.

## `sources/bpf-next/drivers/regulator/mp5416.c`
- Purpose: regmap/I2C regulator driver for MPS MP5416 and MP5496 PMICs, exposing four bucks and four LDOs with current limits, active discharge, and buck ramp-rate control.
- Important symbols/config: `MP5416BUCK` and `MP5416LDO` macros build the descriptor tables; `mp5416_regulators_desc` vs `mp5496_regulators_desc` differ mainly in voltage range selection for BUCK2/4; current-limit tables and `mp5416_buck_ramp_table[]` encode hardware tuning values.
- Dependencies/integration: relies almost entirely on generic regulator-regmap ops; the device variant is selected through OF/I2C match data and the corresponding static descriptor array is registered in probe.
- Risks/study notes: the probe stores match data in a function-static `desc` pointer, so descriptor selection is global rather than stack-local. There is no chip-ID verification, so compatibility relies on bus ID / DT correctness.

## `sources/bpf-next/drivers/regulator/mp8859.c`
- Purpose: single-output buck regulator driver for the MPS MP8859, with custom split-register voltage programming, mode selection, current limiting, and status/error reporting.
- Important symbols/config: voltage selector spans `MP8859_VOUT_L_REG` and `MP8859_VOUT_H_REG` and is committed via `MP8859_GO_BIT`; `MP8859_CTL1_REG` carries enable/discharge/mode; `MP8859_STATUS_REG` exposes power-good, OTP/OTW, and CC/CV current-limit status.
- Dependencies/integration: uses regmap with explicit readable/volatile tables, registers one `mp8859_dcdc` regulator, and validates manufacturer/device IDs before registration.
- Risks/study notes: visible correctness issues stand out. `mp8859_get_error_flags()` sets bits in local `status` instead of `*flags`, so callers never receive the computed flags. `mp8859_set_current_limit()` appears to write `cur_val - i` / `cur_val + i` inside the ramp loops instead of the loop variable itself, which likely produces wrong intermediate values. `mp8859_set_voltage_time_sel()` also looks suspicious on units: the comment says 1 mV/us and 10 mV selectors, but the returned delay is scaled by an extra `1000`.

## `sources/bpf-next/drivers/regulator/mp886x.c`
- Purpose: shared regulator driver for MP8867 and MP8869 buck converters, with model-specific slew tables, switch-frequency programming, and feedback-divider-aware voltage reporting.
- Important symbols/config: `struct mp886x_cfg_info` carries per-chip ops, slew rates, and switch-frequency encoding; `MP886X_V_BOOT` indicates feedback-loop scaling mode; MP8867 and MP8869 each supply custom `set/get_voltage_sel()` behavior around that bit.
- Dependencies/integration: OF match data selects `mp8867_ci` vs `mp8869_ci`; probe requires regulator init data, `mps,fb-voltage-divider`, and an `enable` GPIO, then registers one regulator using a dynamically populated `regulator_desc`.
- Risks/study notes: the feedback-divider logic is the critical part of this driver. `mp886x_set_mode()` ignores the return value from `regmap_update_bits()` and always returns success, which can mask I/O failures. Frequency programming logs invalid values but does not fail probe.

## `sources/bpf-next/drivers/regulator/mpq7920.c`
- Purpose: MPS MPQ7920 PMIC regulator driver covering four bucks and five LDOs, with current-limit support, buck soft-start/ramp configuration, active discharge, and a DT parse callback for per-buck tuning.
- Important symbols/config: descriptor tables are built with `MPQ7920BUCK` and `MPQ7920LDO`; `mpq7920_parse_cb()` consumes per-regulator DT knobs like `mps,buck-ovp-disable`, `mps,buck-phase-delay`, and `mps,buck-softstart`; `mpq7920_set_ramp_delay()` maps user delays onto the global slew register.
- Dependencies/integration: depends on `mpq7920.h` register definitions, uses regmap + generic regulator-regmap helpers, reads a top-level `mps,switch-freq` property from the `regulators` DT node, and registers all regulators unconditionally.
- Risks/study notes: buck configuration is partly global (`MPQ7920_REG_CTL0`) and partly per-buck via register offsets derived from regulator IDs. The RTC LDO is modeled as always-on by omitting enable ops. Descriptor mutation happens in the DT parse callback by writing `soft_start_val_on` into the shared descriptor array.

## `sources/bpf-next/drivers/regulator/mpq7920.h`
- Purpose: private register/mask header for the MPQ7920 driver.
- Important symbols/config: defines the per-buck/LDO register blocks, common masks (`MPQ7920_MASK_VREF`, `..._ILIM`, `..._DISCHARGE`, `..._SOFTSTART`, `..._SWITCH_FREQ`, `..._DVS_SLEWRATE`), and voltage limits used to compute `n_voltages`.
- Dependencies/integration: consumed directly by `mpq7920.c` macros and register operations.
- Risks/study notes: `MPQ7920_LDO1_REG_B` is defined as `0x0`, which is unusual beside the otherwise contiguous map and worth validating against hardware docs. `MPQ7920_OVP_DISABLE` is expressed as `~(0x40)`, relying on masked writes to trim the all-ones complement.

## `sources/bpf-next/drivers/regulator/mt6311-regulator.c`
- Purpose: simple I2C/regmap regulator driver for MediaTek MT6311, exposing one programmable buck (`VDVFS`) and one enable-only LDO (`VBIASN`).
- Important symbols/config: descriptors are created with `MT6311_BUCK` and `MT6311_LDO`; voltage range is fixed at 600000–1393750 uV in 6250 uV steps; probe validates the silicon revision using `MT6311_SWCID`.
- Dependencies/integration: relies on the private header for register/mask definitions, generic regmap regulator ops, OF/I2C matching, and direct registration of both regulators once the chip ID matches one of E1/E2/E3.
- Risks/study notes: intentionally minimal driver. There is no special DT parsing beyond standard regulator subnodes, and any unsupported chip ID aborts probe early.

## `sources/bpf-next/drivers/regulator/mt6311-regulator.h`
- Purpose: private MT6311 register and bit-mask definitions used by the regulator driver.
- Important symbols/config: register addresses cover the VDVFS block, LDO block, interrupt block, and frequency meter; masks define enable/voltage selection bits for `VDVFS11` and the `VBIASN` LDO.
- Dependencies/integration: only used by `mt6311-regulator.c`.
- Risks/study notes: this header mostly documents the chip’s register ABI; it is useful when checking that descriptor macros point at the intended control and monitor registers.

## `sources/bpf-next/drivers/regulator/mt6315-regulator.c`
- Purpose: SPMI regulator driver for MediaTek MT6315 buck regulators, with four programmable bucks, per-platform PWM-mode masks, and an explicit shutdown power-off sequence.
- Important symbols/config: `struct mt6315_regulator_info` augments `regulator_desc` with status and low-power mode metadata; `MT_BUCK` builds each buck descriptor; `mt6315_regulator_get_mode()` and `_set_mode()` use `modeset_mask[]` prepared from the SPMI slave ID (`usid`) to handle shared/4-phase PWM control registers.
- Dependencies/integration: uses regmap-over-SPMI, standard regulator framework linear-range helpers, OF mode mapping, and a driver-private `mt_regulator_init_data` passed as `driver_data` to all regulators.
- Risks/study notes: the mode logic is the interesting part. For `REGULATOR_MODE_NORMAL`, the implementation returns `-EINVAL` if the current mode is already normal rather than treating it as a no-op. Shutdown writes a protection key sequence before enabling PMIC power-off behavior.

## `sources/bpf-next/drivers/regulator/mt6316-regulator.c`
- Purpose: newer SPMI regulator driver for MT6316 variants, supporting 2-phase, 3-phase, and 4-phase packaging/topology variants with set/clear enable registers and 9-bit big-endian voltage selectors.
- Important symbols/config: `mt6316_be9_to_cpu()` / `mt6316_cpu_to_be9()` convert the unusual selector encoding; `MT6316_BUCK` builds each descriptor with shared mode and LP-control metadata; compatible strings select one of three regulator group layouts.
- Dependencies/integration: uses `devm_regmap_init_spmi_ext()`, standard linear-voltage helpers, custom enable/disable functions using `EN_SET_OFFSET`/`EN_CLR_OFFSET`, and reads `MT6316_CHIP_ID` twice because the first access is expected to wake the PMIC.
- Risks/study notes: the nonstandard 9-bit selector format is the key detail. Mode handling mirrors newer MediaTek PMICs: FAST via a modeset bit, IDLE via a low-power bit, NORMAL by clearing one or the other. The driver does not define a `regulators_node`, so it relies on per-regulator `of_match` only.

## `sources/bpf-next/drivers/regulator/mt6323-regulator.c`
- Purpose: MediaTek MT6323 platform regulator driver, registering a large mixed set of bucks, fixed LDOs, table-based LDOs, and standby-capable LDOs on top of the MT6397 MFD regmap.
- Important symbols/config: `struct mt6323_regulator_info` tracks per-regulator status, alternate VSEL-on registers, and optional low-power mode bits; `MT6323_BUCK`, `MT6323_LDO`, and `MT6323_REG_FIXED` build the descriptor table; `mt6323_set_buck_vosel_reg()` switches BUCK VSEL source depending on hardware-control state.
- Dependencies/integration: depends on MT6397 core and MT6323 register headers; probe first resolves active BUCK voltage registers, reads chip ID, then registers every entry in `mt6323_regulators[]`.
- Risks/study notes: this driver mutates global descriptor state (`desc.vsel_reg`) at probe time to match live hardware control mode. Many LDOs expose standby mode via separate mode bits; some fixed regulators carry mode ops but deliberately reject them when `modeset_mask` is zero.

## `sources/bpf-next/drivers/regulator/mt6331-regulator.c`
- Purpose: MediaTek MT6331 platform regulator driver with several DVFS bucks plus a large set of table/fixed/AO LDOs, derived from the MT6323 style but with extra status-register handling for some rails.
- Important symbols/config: `struct mt6331_regulator_info` adds `status_reg/status_mask` for rails without a query-enable bit; macros differentiate AO LDOs, standard LDOs, and special `LDO_S` regulators; `mt6331_set_buck_vosel_reg()` chooses active BUCK VSEL banks based on control bits.
- Dependencies/integration: sits on MT6397 MFD regmap and registers all regulators after validating chip revision. Revision `0x10` is explicitly rejected because VSEL interpretation differs and could overvolt hardware.
- Risks/study notes: `status_reg/status_mask` fields are only useful if the chosen ops actually expose status. The `mt6331_volt_table_no_qi_ops` used by `LDO_S` regulators omit `get_status`, so those extra status fields are not consumed through the regulator API here. As with MT6323, BUCK descriptors are mutated at probe.

## `sources/bpf-next/drivers/regulator/mt6332-regulator.c`
- Purpose: MediaTek MT6332 regulator driver, structurally similar to MT6331/MT6323 but with a different mix of bucks, a boost rail, a linear VSRAM LDO, and AO LDOs.
- Important symbols/config: `struct mt6332_regulator_info` matches the MT6331 shape; macros cover BUCK, linear-range LDO, table LDO, AO LDO, and fixed rails; `mt6332_get_status()` can use either query-enable bits or dedicated status-register bits.
- Dependencies/integration: uses MT6397 core + MT6332 register headers; probe switches BUCK VSEL banks with `mt6332_set_buck_vosel_reg()`, rejects unsupported chip revision `0x10`, then registers all descriptors.
- Risks/study notes: the interesting distinction here is `MT6332_LDO_LINEAR`, used for `VSRAM_DVFS2`, which behaves more like a BUCK-backed linear-range rail with low-power mode support. Descriptor mutation of `vsel_reg` at probe follows the same hardware-control pattern as the other MediaTek PMIC drivers.

## `sources/bpf-next/drivers/regulator/mt6357-regulator.c`
- Purpose: MediaTek MT6357 regulator driver for a modern MT6397-family PMIC, exposing bucks, selector-table LDOs, linear VSRAM LDOs, and fixed rails.
- Important symbols/config: `struct mt6357_regulator_info` stores “DA” monitor registers for true voltage readback; macros `MT6357_BUCK`, `MT6357_LDO`, `MT6357_LDO1`, and `MT6357_REG_FIXED` build descriptors; large selector tables encode sparse analog settings for many LDOs.
- Dependencies/integration: runs as a platform child of the MT6397 MFD, inherits the parent OF node with `device_set_of_node_from_dev()`, and uses generic regulator-regmap ops plus the custom `mt6357_get_buck_voltage_sel()` for monitor-backed readout.
- Risks/study notes: LDO voltage tables contain many zeros, meaning selector space is sparse and only `map_voltage_iterate`/table-based lookup is safe. The driver registers every regulator unconditionally and assumes the DA monitor registers mirror effective selector state for BUCKs and linear VSRAM rails.

## `sources/bpf-next/drivers/regulator/mt6358-regulator.c`
- Purpose: shared MediaTek regulator driver for MT6358 and MT6366 PMICs, handling many BUCK/LDO/fixed rails with a mix of linear, sparse pickable-range, and monitor-backed selector models.
- Important symbols/config: `struct mt6358_regulator_info` includes status, monitor VSEL, and BUCK mode metadata; `MT6358_*` and `MT6366_*` macro families build separate descriptor tables for the two PMIC variants; pickable-range LDOs use `linear_range_selectors_bitfield` tables to model sparse selector encodings.
- Dependencies/integration: plugs into the MT6397 core platform model, selects the descriptor table from `chip_id`, uses `mt6358_sync_vcn33_setting()` to collapse two hardware enable bits into one logical VCN33 regulator, then registers all rails.
- Risks/study notes: this file’s main complexity is sparse-selector LDO modeling and cross-variant sharing. The VCN33 synchronization function changes live hardware state at probe so the regulator model stays consistent. `n_voltages` for pickable-range LDOs is computed mechanically as `ARRAY_SIZE(ranges) * 11`, so consumers must rely on the pickable-range helpers rather than assuming dense selectors.
