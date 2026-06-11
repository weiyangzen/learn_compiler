## `sources/bpf-next/drivers/regulator/da9062-regulator.c`
- Purpose: platform regulator driver for Dialog DA9061/DA9062 PMICs, registering BUCK/LDO rails with Linux regulator core and mapping chip-specific register fields into generic regulator ops.
- Important symbols: `da9062_regulator_info` carries `regulator_desc` plus `reg_field`s for mode/suspend/sleep/overcurrent; `local_da9061_regulator_info[]` and `local_da9062_regulator_info[]` are the static capability tables; `da9062_buck_ops`/`da9062_ldo_ops` define supported regulator callbacks.
- Configuration: per-rail voltage/current ranges, enable/vsel/csel registers, suspend voltage register, and sleep/suspend mode bitfields are all hardcoded in the info tables. DT matching relies on `of_match` names like `buck1`/`ldo1` under `regulators`.
- Dependencies: regulator core helpers (`regulator_*_regmap`), `regmap_field`, parent MFD core `struct da9062`, register definitions from `linux/mfd/da9062/registers.h`, and DT mode constants from `dlg,da9063-regulator.h`.
- Integration role: `da9062_regulator_probe()` picks the proper table by `chip->chip_type`, allocates per-rail `regmap_field`s, registers each regulator, and optionally wires the `"LDO_LIM"` IRQ so LDO overcurrent status bits in `STATUS_D` become regulator notifier events.
- Risks/study notes: `da9062_buck_set_suspend_mode()` writes `regl->mode` rather than a distinct suspend-mode field, so suspend mode shares the normal mode register path by design; `da9062_buck_get_mode()` falls back to `sleep` bit interpretation for unrecognized mode values; `oc_event` exists only for LDOs in the visible tables.

## `sources/bpf-next/drivers/regulator/da9063-regulator.c`
- Purpose: richer DA9063/DA9063L platform regulator driver covering BUCKs, merged-BUCK modes, LDOs, suspend controls, overcurrent notifiers, and voltage monitor enable bits.
- Important symbols: `BFIELD()` compresses mask-to-`REG_FIELD` setup; `da9063_regulator_info` adds `vmon`; descriptor-building macros `DA9063_LDO`, `DA9063_BUCK`, and `DA9063_BUCK_COMMON_FIELDS` generate the large static table; `regulators_models[]` trims the table for DA9063L.
- Configuration: model selection depends on `da9063->type`; runtime BUCK merge state comes from `DA9063_REG_CONFIG_H` and removes incompatible entries (`BCORE1/2` vs `BCORES_MERGED`, `BMEM/BIO` vs merged form). DT parsing uses `da9063_matches[]` and stores init data/of_nodes by regulator ID.
- Dependencies: parent DA9063 MFD core and registers, regulator DT parsing (`of_regulator_match`), regmap fields, and regulator core suspend/current-limit helpers.
- Integration role: `da9063_regulator_probe()` parses DT, chooses model table, checks merge bits, allocates only usable regulators, validates XVP constraints from `init_data`, registers each regulator, and binds `"LDO_LIM"` IRQ to `da9063_ldo_lim_event()`.
- Risks/study notes: overdrive support is special-cased only for BCORE/BPRO-style BUCKs via `DA9063_REG_CONFIG_H`; current limit programming doubles/halves effective limits when overdrive toggles; XVP support is limited to enable/disable via `vmon` and explicitly requires UV/OV limits/severity to match.

## `sources/bpf-next/drivers/regulator/da9121-regulator.c`
- Purpose: I2C regulator driver for multiple Dialog buck-converter families (`DA9121/22/30/31/32/9217/9220/9141/9142`) with variant-specific current ranges, modes, descriptors, and IRQ/event handling.
- Important symbols: `struct da9121` is the device state; `variant_parameters[]` maps logical variant to buck count/phase/current range; `local_da9121_regulators[][]` picks regulator descriptors per variant; `status_event_handling[]` defines IRQ-to-notifier behavior.
- Configuration: subtype comes from OF match data, then `da9121_assign_chip_model()` maps it to `variant_id` plus 1-channel or 2-channel `regmap_config`; optional DT properties include `dlg,no-gpio-control`, `dlg,irq-polling-delay-passive-ms`, per-buck `enable-gpios`, and `dlg,ripple-cancel`.
- Dependencies: I2C/regmap/regulator core, DT bindings header `dlg,da9121-regulator.h`, regulator platform data `linux/regulator/da9121.h`, GPIO consumer API, threaded IRQs, and delayed workqueue polling.
- Integration role: probe allocates chip state, validates device/variant IDs from OTP registers, masks IRQs, registers per-buck regulators, then optionally enables IRQ-based event handling with persistent-event masking plus delayed polling until status clears.
- Risks/study notes: `da9121_of_parse_cb()` appears to set ripple-cancel only when `of_property_read_u32()` fails its truth test, so visible logic looks inverted relative to usual kernel style; `da9121_irq_handler()` always notifies on `chip->rdev[DA9121_IDX_BUCK1]`, even for BUCK2-specific events; `da9121_i2c_probe()` does not visibly call `i2c_set_clientdata()`, but `remove()` expects it.

## `sources/bpf-next/drivers/regulator/da9121-regulator.h`
- Purpose: shared local header defining register map, bitfields, subtype/variant enums, and polling constants for the DA9121-family driver.
- Important symbols: `enum da9121_variant`, `enum da9121_subvariant`, all `DA9121_REG_*`/`DA9xxx_REG_*` addresses, event/status/mask bit macros, OTP device/variant constants, and polling bounds (`DA9121_DEFAULT_POLLING_PERIOD_MS`, etc.).
- Configuration relevance: this file is the ABI map between driver logic and hardware layout, including differences between channel 1 and channel 2 register banks and DA914x device IDs.
- Dependencies: pulls DT binding values from `<dt-bindings/regulator/dlg,da9121-regulator.h>` for BUCK mode/ripple-cancel semantics used by OF mapping.
- Integration role: consumed almost entirely by `da9121-regulator.c` for regmap range tables, mode mapping, IRQ/event decoding, and variant validation.
- Risks/study notes: register coverage includes some DA914x-only GPIO/ADMUX registers not used in the visible `.c`; the driver relies on these raw masks directly rather than `regmap_field`, so mask correctness is critical.

## `sources/bpf-next/drivers/regulator/da9210-regulator.c`
- Purpose: simple I2C regulator driver for a single DA9210 buck converter with voltage/current control and event IRQ translation.
- Important symbols: `struct da9210` holds a single `rdev` plus `regmap`; `da9210_reg` is the sole `regulator_desc`; `da9210_irq_handler()` maps hardware events to `REGULATOR_EVENT_*` notifications and clears handled bits.
- Configuration: voltage range is fixed at 300 mV to 1570 mV in 10 mV steps; current-limit table has 16 entries; DT compatible is `"dlg,da9210"`, otherwise platform data may provide `da9210_constraints`.
- Dependencies: I2C/regmap/regulator core, local register header, optional OF init data via `of_get_regulator_init_data()`.
- Integration role: probe initializes regmap, masks all interrupts before registration, registers the regulator, requests IRQ if present, then unmasks only selected event bits in `MASK_B`.
- Risks/study notes: no custom mode/suspend ops are exposed despite header definitions for them; the IRQ path treats `TEMP_WARN` and `TEMP_CRIT` identically as `OVER_TEMP`; no remove callback is needed because registration and IRQ request are devm-managed.

## `sources/bpf-next/drivers/regulator/da9210-regulator.h`
- Purpose: local hardware-definition header for DA9210, including platform data wrapper and full register/bit macro set.
- Important symbols: `struct da9210_pdata`, page-selection registers, system/event/mask/control registers, buck voltage/current registers, GPIO configuration fields, and mode/voltage-selection masks.
- Configuration relevance: describes multi-page register addressing (`PAGE_CON`, page 0/page 2) and the encoded BUCK modes/current limits used by the driver and any out-of-tree users.
- Dependencies: requires regulator core types for `struct regulator_init_data`.
- Integration role: supports `da9210-regulator.c`; many defined fields are currently unused there, suggesting the driver intentionally exposes only a subset of the chip.
- Risks/study notes: macros cover more functionality than the visible driver implements, so anyone extending the driver should verify page-switch behavior and unused control bits carefully.

## `sources/bpf-next/drivers/regulator/da9211-regulator.c`
- Purpose: I2C regulator driver for DA9211/12/13/14/15 and DA9223/24/25 multi-buck families, with DT/platform-data parsing, per-chip current limits, optional enable GPIOs, and overcurrent IRQ handling.
- Important symbols: `struct da9211`, `da9211_regmap_range[]` for paged register access, per-chip current tables (`da9211_current_limits`, etc.), `da9211_buck_ops`, and `DA9211_BUCK()` macro-generated descriptors.
- Configuration: driver reads `DA9211_REG_DEVICE_ID` to classify chips into `DA9211`, `DA9213`, or `DA9215` current-limit behavior; DT parsing expects `regulators` children named `BUCKA`/`BUCKB` and optional `enable` GPIOs.
- Dependencies: I2C/regmap/regulator core, GPIO consumer API, regulator DT parsing, dt-binding mode constants `dlg,da9211-regulator.h`, local paged-register header.
- Integration role: probe sets up paged regmap, loads/derives `pdata`, validates whether platform declared one or two bucks matches `CONFIG_E.SLAVE_SEL`, registers active regulators, unmasks matching overcurrent IRQ bits, and installs a threaded IRQ handler.
- Risks/study notes: `da9211_regulator_init()` uses platform-declared `num_buck` as a hard consistency check against hardware configuration; only overcurrent IRQs are surfaced, even though the header exposes more events; current-limit programming packs both bucks into `DA9211_REG_BUCK_ILIM` via nibble shifts.

## `sources/bpf-next/drivers/regulator/da9211-regulator.h`
- Purpose: local register/bit definition header for the DA9211-family dual-buck devices.
- Important symbols: register addresses for status/event/mask/GPIO/BUCK control, page-window settings, `DA9211_SLAVE_SEL`, current-limit masks, per-buck mode fields, and `DA9211_REG_DEVICE_ID`.
- Configuration relevance: encodes the hardware ABI used by the driver for paged register access, dual-buck enable/vsel selection, and event-mask handling.
- Dependencies: none beyond kernel base headers pulled by users.
- Integration role: consumed by `da9211-regulator.c`; the OF-facing mode mapping in the `.c` relies on constants also provided via included external DT bindings.
- Risks/study notes: page selector differs from DA9210 (`SHIFT`/`MASK`), so these headers are not interchangeable; several macros refer to GPIO alternate functions and power-good events currently unused by the visible driver.

## `sources/bpf-next/drivers/regulator/db8500-prcmu.c`
- Purpose: platform regulator driver exposing DB8500 PRCMU-controlled power rails and EPOD power-domain switches through the regulator framework.
- Important symbols: basic ops (`db8500_regulator_ops`) only track software enable state plus shared power-state reference count; switch ops (`db8500_regulator_switch_ops`) call `enable_epod()`/`disable_epod()` around PRCMU EPOD state transitions; `dbx500_regulator_info[]` is the full descriptor table.
- Configuration: descriptors include DT `of_match` names like `db8500_vape` and switch entries mapping to PRCMU `EPOD_ID_*`; some rails set fixed voltage or `exclude_from_power_state`, and some EPOD switches start with `is_enabled = true`.
- Dependencies: shared `dbx500-prcmu.h`, PRCMU API (`prcmu_set_epod()`), regulator core, platform data for per-regulator init data, optional debug hooks in `ux500_regulator_debug_init()`.
- Integration role: probe iterates the static table, registers every regulator with shared driver data, and initializes debugfs state dumping if enabled.
- Risks/study notes: enable/disable state is mostly software-tracked, not re-read from hardware; EPOD shared state is stored in global arrays `epod_on[]`/`epod_ramret[]`, so correctness depends on all state transitions going through this driver.

## `sources/bpf-next/drivers/regulator/dbx500-prcmu.c`
- Purpose: common UX500 helper code shared by DBX500/DB8500 PRCMU regulator drivers, mainly power-state reference counting and optional debugfs instrumentation.
- Important symbols: global `power_state_active_cnt` protected by `power_state_active_lock`; `power_state_active_enable()`/`power_state_active_disable()` adjust the refcount; under `CONFIG_REGULATOR_DEBUG`, `ux500_regulator_debug_init()` creates debugfs files and captures before/after suspend arrays.
- Dependencies: regulator debug support, debugfs, seq_file, shared `struct dbx500_regulator_info`.
- Integration role: DB8500 regulator ops call the power-state helpers for non-excluded rails; platform driver invokes debug init/exit around lifecycle.
- Risks/study notes: without `CONFIG_REGULATOR_DEBUG`, all debug helpers compile to no-ops; `power_state_active_disable()` logs and returns `-EINVAL` on underflow, so callers must preserve enable/disable balance.

## `sources/bpf-next/drivers/regulator/dbx500-prcmu.h`
- Purpose: shared declaration header for the DBX500 PRCMU regulator helpers and regulator metadata.
- Important symbols: `struct dbx500_regulator_info` combines `regulator_desc` with software state, EPOD ID, RAM-retention flag, and `exclude_from_power_state`; prototypes for power-state helpers and optional debug helpers.
- Dependencies: regulator core types and `platform_device`.
- Integration role: used by both `db8500-prcmu.c` and `dbx500-prcmu.c` to keep driver-private state layout consistent.
- Risks/study notes: the struct is both descriptor storage and mutable runtime state, so it is used as static global storage in `db8500-prcmu.c` rather than per-instance allocations.

## `sources/bpf-next/drivers/regulator/devres.c`
- Purpose: device-resource-managed wrappers for regulator consumer/provider APIs, plus managed notifier/supply-alias/IRQ-helper support.
- Important symbols: `_devm_regulator_get()` underpins the various `devm_regulator_get*()` helpers; `devm_regulator_register()` wraps provider registration; `devm_regulator_bulk_*()` manages arrays of consumers; `devm_regulator_irq_helper()` binds lifetime of generic IRQ helpers to a device.
- Dependencies: regulator core internals (`internal.h`), devres framework, regmap, notifier infrastructure, optional OF consumer lookup.
- Integration role: foundational infrastructure used by many regulator drivers/consumers to avoid explicit cleanup on detach or error unwinding.
- Risks/study notes: `devm_regulator_bulk_put()` assumes `consumers[0].consumer` is valid to locate the owning device; `devm_regulator_get_enable_read_voltage()` deliberately uses optional-get semantics so absent supplies return `-ENODEV` instead of dummy-regulator `-EINVAL`.

## `sources/bpf-next/drivers/regulator/dummy.c`
- Purpose: registers a global always-on dummy regulator for systems/testing setups that need a placeholder supply.
- Important symbols: exported global `dummy_regulator_rdev`; static `dummy_initdata` sets `always_on`; `regulator_dummy_init()` creates a faux device named `"reg-dummy"` whose probe registers the regulator.
- Dependencies: faux device framework, regulator core, shared declaration in `dummy.h`.
- Integration role: likely initialized by regulator core startup so consumer lookups can fall back to a harmless dummy provider.
- Risks/study notes: `dummy_ops` is empty, so this is a pure placeholder with no controllable behavior; lifetime is tied to the faux device.

## `sources/bpf-next/drivers/regulator/dummy.h`
- Purpose: tiny declaration header for the dummy regulator support.
- Important symbols: `extern struct regulator_dev *dummy_regulator_rdev;` and `regulator_dummy_init()`.
- Integration role: lets other regulator-core files reference the globally registered dummy provider.
- Risks/study notes: no API beyond initialization and exported pointer; this is internal glue, not a full driver contract.

## `sources/bpf-next/drivers/regulator/event.c`
- Purpose: generic netlink publisher for regulator events so user space can subscribe to regulator notifications.
- Important symbols: `reg_event_genl_family`, multicast group `REG_GENL_MCAST_GROUP_NAME`, and `reg_generate_netlink_event()` which packages `struct reg_genl_event` into a genetlink multicast.
- Dependencies: regulator netlink ABI in `regnl.h`, generic netlink core, atomic sequence numbers.
- Integration role: other regulator framework code can call `reg_generate_netlink_event()` to propagate events outside kernel space; family registration happens at `fs_initcall`.
- Risks/study notes: initialization logs only a warning on genetlink registration failure and otherwise continues; the visible code does not show which in-kernel paths invoke `reg_generate_netlink_event()`.

## `sources/bpf-next/drivers/regulator/fan53555.c`
- Purpose: I2C buck-regulator driver for multiple closely related programmable converters from Fairchild, Rockchip, Silergy, and TCS, with vendor/chip-ID-specific voltage ranges and mode/ramp control.
- Important symbols: `struct fan53555_device_info` centralizes per-chip register layout and voltage characteristics; vendor-specific setup helpers (`fan53555_voltages_setup_*`, `rk8602_voltages_setup_rockchip`, etc.) fill those fields; `fan53555_regulator_ops` exposes voltage, enable, mode, suspend-voltage, and ramp-delay support.
- Configuration: DT compatible selects vendor family; platform data or DT supplies regulator init data plus `fcs,suspend-voltage-selector`; some legacy non-DT path uses `pdata->slew_rate` if no ramp constraint is set.
- Dependencies: I2C/regmap/regulator core, local and exported platform-data headers, OF init-data parsing.
- Integration role: probe reads chip ID/revision from hardware, builds vendor-specific register map layout (`vol_reg`, `sleep_reg`, mode bits, voltage step/count), then registers one regulator descriptor with appropriate linear parameters and ramp table.
- Risks/study notes: hardware support is tightly gated by chip ID/revision tables, returning `-EINVAL` for unlisted variants; `fan53555_set_mode()` ignores `regmap_update_bits()` return values in each switch arm and always returns `0` unless mode is invalid; `sleep_vol_cache` stores the requested uV, not necessarily the rounded selector result.

## `sources/bpf-next/drivers/regulator/fan53880.c`
- Purpose: compact I2C PMIC regulator driver for the FAN53880, exposing four LDOs plus BUCK and BOOST rails via linear-range descriptors.
- Important symbols: `fan53880_regulators[]` contains all six `regulator_desc`s; `FAN53880_LDO()` macro builds the four similar LDO entries; `fan53880_ops` relies entirely on regulator core regmap helpers.
- Configuration: product ID must read `0x01`; rail names and DT `of_match` strings are uppercase (`LDO1`, `BUCK`, `BOOST`) under `regulators`; voltages are described by linear ranges rather than single-step linear descriptors.
- Dependencies: I2C/regmap/regulator core only; there is no custom IRQ, DT parsing callback, or platform-data path visible.
- Integration role: probe creates regmap, verifies product ID, then registers every descriptor against the same device/regmap.
- Risks/study notes: `config.init_data` is explicitly `NULL`, so all policy must come from regulator core’s standard OF matching rather than custom per-rail init data passed here; enable mask for BOOST is `0xff`, implying whole-register semantics.

## `sources/bpf-next/drivers/regulator/fixed-helper.c`
- Purpose: helper for programmatically creating an always-on `reg-fixed-voltage` platform device from in-kernel code.
- Important symbols: `struct fixed_regulator_data` packages `fixed_voltage_config`, embedded `regulator_init_data`, and the synthetic `platform_device`; `regulator_register_always_on()` allocates/populates/registers it.
- Dependencies: fixed-regulator public API, platform-device core, string helpers.
- Integration role: consumers elsewhere in the kernel can synthesize a fixed regulator without writing their own platform-device boilerplate.
- Risks/study notes: `platform_device_register()` return value is ignored, so the helper always returns `&data->pdev` once allocation succeeds; cleanup depends on the device release callback freeing the wrapper.

## `sources/bpf-next/drivers/regulator/fixed.c`
- Purpose: generic fixed-regulator platform driver supporting plain fixed rails, clock-gated rails, performance-state-backed rails, optional enable GPIOs, and optional under-voltage IRQ reporting.
- Important symbols: `struct fixed_voltage_data` holds runtime descriptor plus optional clock/performance-state bookkeeping; three ops tables cover no-op, clock-enabled, and genpd-performance-state-enabled flavors; `of_get_fixed_voltage_config()` extracts config from DT.
- Configuration: OF compatibles distinguish behavior: `"regulator-fixed"`, `"regulator-fixed-clock"`, and `"regulator-fixed-domain"`; DT may provide fixed voltage via standard regulator constraints, startup/off-on delays, `vin-supply`, enable GPIO, and an optional IRQ.
- Dependencies: regulator core, GPIO consumer API, clock framework, generic PM domains/OPP, OF regulator parsing, threaded IRQs.
- Integration role: probe builds a runtime `regulator_desc` from platform data or DT, acquires optional GPIO/clock/domain backing, registers the fixed provider, and optionally requests an under-voltage IRQ that reports `REGULATOR_EVENT_UNDER_VOLTAGE`.
- Risks/study notes: fixed voltage is rejected if DT min/max constraints differ; enable GPIO lifecycle is intentionally not devm-managed because the regulator core takes ownership; `enable_counter` is software-maintained for clock/domain-backed variants.

## `sources/bpf-next/drivers/regulator/fp9931.c`
- Purpose: I2C regulator driver for Fitipower FP9931, modeling a small power tree (`v3p3`, `vposneg`, `vcom`) plus optional hwmon temperature reporting and runtime-PM-managed power sequencing.
- Important symbols: `struct fp9931_data` stores regmap, input regulator, GPIOs, completion, and runtime-PM context; `VPOSNEG_table[]` defines non-linear voltage choices; custom ops wrap regmap helpers with `pm_runtime_resume_and_get()`/`put_autosuspend()`.
- Configuration: DT/firmware properties include optional `fitipower,tdly-ms` array for power-on delays, `vin` regulator supply, `pg`, `enable`, and optional `en-ts` GPIOs. Runtime PM gates register access by enabling/disabling `vin_reg` and temperature-sensor GPIO.
- Dependencies: I2C/regmap/regulator core, GPIO consumer API, runtime PM, hwmon, completion/IRQ APIs, regulator consumer API for the upstream `vin` supply.
- Integration role: probe creates regmap, gets upstream supply and GPIOs, installs a rising-edge PGOOD IRQ, enables runtime PM or fallback manual power control, programs timing register if requested, registers the three regulators, and optionally registers an hwmon temp channel.
- Risks/study notes: `fp9931_set_enable()` waits for PGOOD completion but does not check the timeout return value directly, relying on GPIO state afterward; voltage accesses are runtime-PM-wrapped, so any future helper additions must preserve that pattern; `vposneg` enable state is tied to `vcom`/PGOOD rather than its own enable bit.

## `sources/bpf-next/drivers/regulator/gpio-regulator.c`
- Purpose: generic GPIO-controlled regulator driver for rails whose voltage or current level is selected by a GPIO bitfield and optional separate enable GPIO.
- Important symbols: `struct gpio_regulator_data` holds runtime descriptor, GPIO array, state table, and current bitfield state; `gpio_regulator_set_voltage()` and `gpio_regulator_set_current_limit()` pick a matching state and drive the GPIO lines.
- Configuration: OF parser expects `states` pairs (`value`, `gpio-bitmask`), optional `gpios-states`, `regulator-type` (`voltage` or `current`), standard regulator init data, optional `vin-supply`, and optional `enable-at-boot`/`startup-delay-us`.
- Dependencies: platform driver framework, regulator core, OF regulator parsing, GPIO consumer API, public `gpio-regulator.h`.
- Integration role: probe converts DT/platform config into a dynamic `regulator_desc`, acquires level-select GPIOs and optional enable GPIO, computes initial state from GPIO defaults, and registers either a voltage-type or current-type regulator.
- Risks/study notes: voltage selection chooses the smallest acceptable state within `[min,max]`, while current-limit selection chooses the largest acceptable state within range; the undocumented `enable-at-boot` property is explicitly preserved only for DT ABI compatibility; GPIO descriptors are named after the regulator for easier tracing.
