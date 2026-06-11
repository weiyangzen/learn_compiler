## `sources/bpf-next/drivers/regulator/pf0900-regulator.c`
- Purpose: I2C/regmap regulator driver for NXP PF0900 PMIC, registering 5 bucks, 3 LDOs, and `vaon`, plus threaded IRQ-based fault notification.
- Important symbols: `struct pf0900_regulator_desc` extends `regulator_desc` with suspend state fields; `pf0900_regulators[]` is the full regulator catalog; `crc8_j1850()`, `pf0900_regmap_read()`, and `pf0900_regmap_write()` implement optional SMBus CRC framing via DT property `nxp,i2c-crc-enable`.
- Dependencies/integration: relies on Linux regulator core, regmap custom bus ops, I2C SMBus byte/word access, OF matching (`nxp,pf0900`), and regulator notifier chains from `pf0900_irq_handler()`.
- Configuration behavior: bucks expose run/standby voltages, ramp delay table, and suspend enable/disable hooks; probe unmasks UV/OV/ILIM interrupts and validates `DEV_ID`/`DEV_FAM`.
- Risks: `pf0900_regulators[]` is `static const`, but `pf0900_set_suspend_voltage()` writes `suspend_voltage_cache` through cast-away const driver data, which is a real correctness risk if the array lands in read-only memory. Also the regmap marks the whole register range volatile, effectively disabling useful caching.
- Study notes: this file is a good example of custom regmap transport layered under otherwise standard regulator ops; fault handling is per-status-register, not per-regulator IRQ domain.

## `sources/bpf-next/drivers/regulator/pf1550-regulator.c`
- Purpose: PF1550 regulator subdriver for an MFD-style parent, registering 7 regulators and wiring parent-provided platform IRQs into regulator notifications.
- Important symbols: `struct pf1550_desc` adds standby voltage/enable metadata; `PF_SW/PF_LDO/PF_VREF` macros generate descriptors; `pf1550_set_ramp_delay()` programs a bit in `vsel_reg + 4`.
- Dependencies/integration: depends on `linux/mfd/pf1550.h` for register/IRQ IDs and on parent `pf1550_ddata` for `regmap`, `dvs1_enable`, and `dvs2_enable`; probe runs as platform device `pf1550-regulator`.
- Configuration behavior: `SW1`/`SW2` dynamically switch from linear DVS ops to table-based ops if OTP says DVS is disabled; suspend enable/disable and suspend voltage programming are implemented for bucks and LDOs.
- Risks: IRQ dispatch looks suspicious: SW1/SW2/SW3 current-limit cases notify only the regulator named `"SW3"`, and LDO fault cases notify only `"LDO3"`, regardless of which IRQ fired. That is likely a bug or incomplete implementation.
- Study notes: the file shows a pattern where per-device descriptor copies are mutated at probe time to reflect OTP capability.

## `sources/bpf-next/drivers/regulator/pf530x-regulator.c`
- Purpose: simple single-regulator I2C driver for PF5300/PF5301/PF5302 family, exposing only `SW1`.
- Important symbols: `pf530x_identify()` decodes family, device ID, revision, metal layer, and program IDs; `pf530x_get_status()` and `pf530x_get_error_flags()` map PMIC status bits to regulator core status/error APIs.
- Dependencies/integration: standard `devm_regmap_init_i2c()`, regulator core linear-range helpers, OF match for `nxp,pf5300`, I2C IDs for `pf5300/pf5301/pf5302`.
- Configuration behavior: regulator descriptor uses linear range `500000..1200000`? actually `500000 + 140 * 5000` up to `1.2V`; bypass is controlled via `SW1_CTRL2`; probe requires regulator init data from the device node itself.
- Risks: visible OF table only matches `nxp,pf5300`, while `pf5301`/`pf5302` are only in the I2C ID table, so DT-based instantiation for those variants is not visible here. The driver also assumes the PMIC node doubles as the regulator node.
- Study notes: unlike older PMIC drivers, this one uses regulator status/error callbacks instead of notifier-only IRQ reporting.

## `sources/bpf-next/drivers/regulator/pf8x00-regulator.c`
- Purpose: I2C regulator driver for PF8100/PF8121A/PF8200, registering 4 LDOs, 7 bucks, and `vsnvs`.
- Important symbols: `pf8x00_regs_data[]` is the full descriptor table built by macros; `pf8x00_of_parse_cb()` handles per-regulator DT tuning; `pf8x00_suspend_enable()/set_suspend_voltage()` implement standby control.
- Dependencies/integration: uses regmap over I2C, regulator core current-limit helpers, OF properties `nxp,ilim-ma` and `nxp,phase-shift`, and compatible strings `nxp,pf8100`, `nxp,pf8121a`, `nxp,pf8200`.
- Configuration behavior: bucks 1-6 use linear ranges and programmable current limits; buck7 uses a voltage table; `nxp,ilim-ma` is explicitly deprecated in favor of `regulator-max-microamp`.
- Risks: `pf8x00_regs_data[]` is mutable global state, and `suspend_voltage_cache` lives inside it, so multiple PMIC instances would share cached suspend voltages and descriptor mutations. That is not per-device safe.
- Study notes: the OF parse callback is the key integration point; current-limit and phase shift are applied during regulator registration, not lazily later.

## `sources/bpf-next/drivers/regulator/pf9453-regulator.c`
- Purpose: I2C regulator driver for PF9453 with 4 bucks and 3 LDO-class rails, including protected-register writes and BUCK2 DVS parsing.
- Important symbols: `pf9453_pmic_write()` wraps unlock/write/lock for protected registers; `pf9453_regulator_set_voltage_sel_regmap()` and `_set_ramp_delay_regmap()` are customized versions of standard regmap helpers; `pf9453_set_dvs_levels()` consumes DT voltage properties.
- Dependencies/integration: regmap over I2C, IRQ thread, optional GPIO `sd-vsel`, DT match `nxp,pf9453`, and regulator core OF parse callback support.
- Configuration behavior: BUCK2 exposes ramp control plus `nxp,dvs-run-voltage` and `nxp,dvs-standby-voltage`; probe configures watchdog reset polarity via `nxp,wdog_b-warm-reset`.
- Risks: IRQ handling only logs warnings and does not forward regulator-specific events or visibly clear interrupt state. Also `PF9453_DVS_LEVEL_STANDBY` and `DPSTANDBY` both map to the same property/register path, so the loop writes the same standby value twice.
- Study notes: this is a good protected-register pattern reference; the LDO1 note about `SD_VSEL` explains why the driver forces a GPIO high before trusting `LDO1OUT_H`.

## `sources/bpf-next/drivers/regulator/pfuze100-regulator.c`
- Purpose: large multi-variant Freescale/NXP PFUZE100/200/3000/3001 regulator driver with per-chip descriptor sets, DT parsing, ramp-delay support, and optional system power-off preparation.
- Important symbols: `struct pfuze_regulator` adds standby metadata and `sw_reg`; `pfuze*_regulators[]` define per-chip rail maps; `pfuze_parse_regulators_dt()` uses `of_regulator_match()`; `pfuze_power_off_prepare()` rewrites modes for shutdown.
- Dependencies/integration: I2C/regmap, DT compatibles `fsl,pfuze100/200/3000/3001`, optional flags `fsl,pfuze-support-disable-sw` and `fsl,pmic-stby-poweroff`, regulator core, sys-off framework.
- Configuration behavior: probe identifies the chip, selects the matching descriptor table, patches voltage tables for some switches based on live register bits, and optionally enables SW disable semantics for old DT compatibility.
- Risks: `pfuze_matches` is a global mutable pointer set during probe, so multiple devices probing concurrently could race on DT match storage. Power-off prepare also ignores regmap write return values.
- Study notes: this is an older-style regulator driver with heavy macro generation and external DT matching arrays rather than per-descriptor `of_match` only.

## `sources/bpf-next/drivers/regulator/pv88060-regulator.c`
- Purpose: PV88060 I2C regulator driver exposing 1 buck, 7 LDOs, and 6 switch outputs with optional IRQ-based under-voltage and over-temperature notifications.
- Important symbols: `struct pv88060_regulator` adds a config register pointer for buck mode control; `PV88060_BUCK/LDO/SW` macros build descriptors; `pv88060_irq_handler()` fan-outs global fault events to all registered rails.
- Dependencies/integration: depends on local header register definitions, regmap-I2C, threaded IRQ, regulator core, and optional platform-provided `regulator_init_data`.
- Configuration behavior: buck supports mode switching and current-limit selection through `CONF1`; LDOs are linear voltage regulators; SW rails are fixed-voltage enable-only regulators.
- Risks: driver treats UV/over-temp as chip-global events and notifies every regulator, which may be coarse but intentional. `regmap_config` has no `max_register`, so access bounds rely on caller discipline.
- Study notes: this is a compact example of descriptor-driven PMIC support with minimal per-rail custom logic.

## `sources/bpf-next/drivers/regulator/pv88060-regulator.h`
- Purpose: register/mask definitions for the PV88060 regulator driver.
- Important symbols: event/mask registers, per-rail config register addresses, enable masks (`PV88060_BUCK_EN`, `PV88060_LDO_EN`, `PV88060_SW_EN`), voltage masks, current-limit and buck-mode masks.
- Dependencies/integration: included directly by `pv88060-regulator.c`; the address constants are effectively the ABI between the driver and hardware.
- Risks: comments imply “LDO1/2/3/4/5/6/7_CONT” while macros use `_CONF`; that is naming-only, not functional, but worth noting when cross-checking datasheets.
- Study notes: the header is straightforward and contains no policy; all behavior is implemented in the `.c` file.

## `sources/bpf-next/drivers/regulator/pv88080-regulator.c`
- Purpose: PV88080 driver for three bucks plus one HVBUCK, with revision-specific register maps for AA and BA silicon.
- Important symbols: `struct pv88080_compatible_regmap` abstracts per-revision addresses; `pv88080_regulator_info[]` holds mutable descriptors; probe reads `CONF2` and `CONF5` to derive actual buck voltage ranges.
- Dependencies/integration: regmap-I2C, threaded IRQ, OF/I2C match data carrying the correct register map, local header macros, regulator core.
- Configuration behavior: BUCK1-3 support mode switching and current limits; HVBUCK is a simpler linear regulator; AA vs BA differences are entirely data-driven.
- Risks: probe mutates global `pv88080_regulator_info[]`, so multiple devices or mixed AA/BA variants in one system would share descriptor state unsafely. That is the main structural risk.
- Study notes: revision abstraction is clean; the driver’s interesting part is dynamic voltage-range derivation from hardware configuration registers.

## `sources/bpf-next/drivers/regulator/pv88080-regulator.h`
- Purpose: register and bit definitions for PV88080 AA/BA variants.
- Important symbols: separate AA/BA register addresses, common event/mask bits, buck enable/mode/current-limit masks, HVBUCK masks, and range-selection fields (`VDAC_RANGE`, `VRANGE_GAIN`).
- Dependencies/integration: consumed by `pv88080-regulator.c` to populate `pv88080_compatible_regmap` tables and decode voltage-range configuration.
- Risks: none visible beyond the usual need to keep AA/BA address tables aligned with datasheet revisions.
- Study notes: this header is key to understanding why the `.c` file can stay generic across silicon revisions.

## `sources/bpf-next/drivers/regulator/pv88090-regulator.c`
- Purpose: PV88090 I2C regulator driver with 3 bucks and 2 LDOs, plus IRQ-based UV/over-temp notification.
- Important symbols: `pv88090_buck_vol[]` encodes alternate BUCK2/3 voltage ranges; probe reads `CONF2` and `BUCK_FOLD_RANGE` to compute the effective range index; `pv88090_irq_handler()` broadcasts chip-level faults.
- Dependencies/integration: regmap-I2C, local header macros, regulator core, optional platform init data, optional DT matching.
- Configuration behavior: bucks support mode switching and current-limit control; LDOs are ordinary linear rails; BUCK2/3 descriptors are patched at probe based on hardware strap/config bits.
- Risks: `pv88090_regulator_info[]` is global mutable state modified at probe, so multi-device or concurrent-probe safety is weak. Fault IRQs are also chip-global, not rail-specific.
- Study notes: this file is structurally similar to `pv88080-regulator.c` but derives fewer per-variant address differences and more runtime range differences.

## `sources/bpf-next/drivers/regulator/pv88090-regulator.h`
- Purpose: register/mask definitions for the PV88090 driver.
- Important symbols: event/mask registers, BUCK/LDO config addresses, voltage and enable masks, BUCK mode/current-limit masks, VDAC range and fold-range gain bits.
- Dependencies/integration: directly included by `pv88090-regulator.c`; defines the ABI surface for dynamic BUCK2/3 voltage-range decoding.
- Risks: `PV88090_REG_LDO3_CONT` is defined but unused in the visible driver, suggesting either shared header ancestry or future expansion.
- Study notes: the `BUCK_FOLD_RANGE` fields matter because the `.c` file composes them with per-buck `CONF2` to select one of three voltage tables.

## `sources/bpf-next/drivers/regulator/pwm-regulator.c`
- Purpose: generic platform driver exposing a regulator implemented by a PWM output, supporting either discrete voltage tables or a continuous duty-cycle-to-voltage mapping.
- Important symbols: `struct pwm_regulator_data`, `pwm_regulator_init_table()`, `pwm_regulator_init_continuous()`, and two regulator-op sets (`voltage_table_ops` vs `voltage_continuous_ops`).
- Dependencies/integration: platform/OF only, PWM subsystem, optional enable GPIO, regulator core constraints from `of_get_regulator_init_data()`, compatible `pwm-regulator`.
- Configuration behavior: DT may provide `voltage-table` for selector-based mode or `pwm-dutycycle-range` plus `pwm-dutycycle-unit` for continuous mode; boot-on handling preserves output voltage before regulator core enables the PWM.
- Risks: continuous mode depends on regulator constraints `min_uV`/`max_uV`; bad or missing constraints could make the voltage math invalid. `of_get_regulator_init_data()` failure is returned as `-ENOMEM`, which is semantically imprecise.
- Study notes: the code carefully handles inverted polarity in continuous mode and preserves duty cycle when the PWM is disabled.

## `sources/bpf-next/drivers/regulator/qcom-labibb-regulator.c`
- Purpose: Qualcomm LAB/IBB platform regulator driver with advanced OCP and short-circuit recovery workflows for PMI8998 display bias supplies.
- Important symbols: `struct labibb_regulator` stores per-rail state, IRQs, recovery counters, and delayed works; `qcom_labibb_set_ocp()` configures hardware OCP IRQ behavior; `qcom_labibb_ocp_*` and `qcom_labibb_sc_*` implement deferred recovery policies.
- Dependencies/integration: parent-provided regmap, child DT nodes `lab`/`ibb`, named IRQs `sc-err` and optional `ocp`, regulator core notifier chain, delayed workqueues, secure-access register writes for current-limit changes.
- Configuration behavior: DT callback parses `qcom,discharge-resistor-kohms` and `qcom,soft-start-us`; descriptors expose active discharge, pull-down, current-limit control, soft-start, and over-current protection hooks.
- Risks: probe error path uses `dev_err_probe(vreg->dev, ...)` before `vreg->dev` is assigned when `sc-err` is missing, which is a real bug. The recovery path also uses `BUG_ON()` after repeated fatal failures, which is intentionally aggressive hardware-protection behavior.
- Study notes: this is more than a register wrapper; it embeds policy for protecting downstream hardware and coordinating LAB/IBB as a coupled pair.

## `sources/bpf-next/drivers/regulator/qcom-pm8008-regulator.c`
- Purpose: platform driver registering seven PM8008 LDOs off a parent “secondary” regmap.
- Important symbols: `pm8008_reg_data[]` is the rail catalog; `pm8008_regulator_set_voltage_sel()` and `_get_voltage_sel()` use little-endian 16-bit millivolt values instead of a simple selector bitfield; ramp delay comes from `LDO_STEPPER_CTL_REG`.
- Dependencies/integration: requires parent platform/MFD device exporting a regmap named `"secondary"`, Linux regulator core, and platform device ID `pm8008-regulator`.
- Configuration behavior: LDO1/2 use NLDO ranges, LDO3-7 use PLDO ranges; each descriptor gets supply name, dropout voltage, enable register, and runtime-derived ramp delay.
- Risks: probe registers regulators without visible DT child parsing in this file, so its integration depends heavily on unseen parent/MFD setup. Descriptor `list_voltage` uses the linear helper while voltage programming uses custom bulk read/write millivolt encoding.
- Study notes: the custom 16-bit voltage programming is the main thing to remember; this driver is not selector-register shaped like most regulator drivers.

## `sources/bpf-next/drivers/regulator/qcom-refgen-regulator.c`
- Purpose: MMIO-backed platform driver for Qualcomm REFGEN regulators, supporting two hardware variants with different enable sequences.
- Important symbols: `sdm845_refgen_desc` uses custom enable/disable/is-enabled routines touching `BIAS_EN` and `BG_CTRL`; `sm8250_refgen_desc` uses standard regmap enable bits in `PWRDWN_CTRL5`.
- Dependencies/integration: OF match on `qcom,sdm845-refgen-regulator` or `qcom,sm8250-refgen-regulator`, MMIO regmap (`32-bit regs, stride 4`), regulator init data from the device node.
- Configuration behavior: regulator is enable-only in visible source; no voltage selection is exposed. Enable time is fixed at 5 units for both variants.
- Risks: SDM845 custom enable/disable/is_enabled paths ignore regmap return values, so I/O failures are silently dropped and `is_enabled` can misreport if reads fail.
- Study notes: this file is intentionally small; the variant-specific behavior is entirely in the descriptor choice, not in probe-time mutation.
