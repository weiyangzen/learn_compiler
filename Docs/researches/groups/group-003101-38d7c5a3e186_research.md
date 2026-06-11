## `sources/bpf-next/drivers/power/supply/ab8500_charger.c`
Purpose: AB8500/AB8505 charger-management driver exposing separate AC and USB `power_supply` devices, programming charger registers, handling charger/USB detection, watchdogs, thermals, and component orchestration with fuel-gauge / battery-temp / charge-algorithm subdrivers.

Important symbols/configuration:
- `struct ab8500_charger` is the core state holder: charger presence/online state, ADC channels, event flags, USB-state tracking, work items, notifier, regulator, and component/master wiring.
- Power-supply descriptors: `ab8500_ac_chg_desc`, `ab8500_usb_chg_desc`; exported properties include health/present/online/current/voltage and USB collapse status via `POWER_SUPPLY_PROP_CURRENT_AVG`.
- Register/value translation tables: `ab8500_charger_voltage_map`, `ab8500_charge_input_curr_map`, `ab8500_charge_output_curr_map`, with helpers `ab8500_voltage_to_regval()`, `ab8500_current_to_regval()`, `ab8500_vbus_in_curr_to_regval()`.
- Enable paths: `ab8500_charger_ac_en()` and `ab8500_charger_usb_en()` set target voltage/current, input current, overshoot bits, LED, regulator, and online flags.
- USB classification: `ab8500_charger_detect_usb_type()`, `ab8500_charger_read_usb_type()`, `ab8500_charger_max_usb_curr()` translate PHY/AB8500 link status into safe current limits.
- Async control is mostly workqueue-driven: detection, watchdog kicking, VBAT rechecks, HW-failure polling, thermal checks, USB state changes, and collapse recovery.
- DT/config inputs visible here: `autopower_cfg` boolean, ADC channel names, `vddadc` regulator, and battery-management data loaded through `ab8500_bm_of_probe()`.

Dependencies:
- ABX500 MFD/register API: `abx500_get/set/mask_and_set_register_interruptible()`.
- Power-supply core and `struct ux500_charger` callbacks from local AB8500 battery-management stack.
- IIO channels for charger voltage/current sensing.
- USB PHY notifier (`usb_get_phy`, `usb_register_notifier`) for host-enumeration current updates.
- Component framework: binds to `ab8500_fg_driver`, `ab8500_btemp_driver`, `ab8500_chargalg_driver`.

Integration role:
- Acts as the charger-facing half of the AB8500 battery-management subsystem.
- Supplies charger status/current/voltage to userspace and to sibling battery-management components through power-supply relationships and component master binding.
- Coordinates startup/shutdown ordering: initializes charger hardware, registers PSYs/IRQs, then binds subcomponents.

Risks:
- Heavy statefulness across many delayed works and IRQs; races around connect/disconnect, suspend, and current stepping are a primary maintenance hazard.
- Chip-revision conditionals (`is_ab8500()`, `is_ab8500_1p1_or_earlier()`, `is_ab8505()`) materially change behavior; regressions can be chip-specific.
- Current stepping/wakelock-style mutex patterns are subtle; suspend returns `-EAGAIN` if stepping is active.
- Some flows intentionally work around hardware bugs or invalid chargers by forcing states; easy to misread as redundant logic.

Study notes:
- Read in layers: register maps and tables first, then AC/USB enable paths, then USB-type detection, then IRQ→workqueue pipelines, then probe/bind lifecycle.
- The driver uses `power_supply_changed()` as its main outward signaling primitive; many “state transitions” are only visible through those notifications.
- `ab8500_charger_usb_notifier_call()` documents a known PHY/API mismatch: current arrives in mA and state is inferred heuristically.

## `sources/bpf-next/drivers/power/supply/ab8500_fg.c`
Purpose: AB8500 fuel-gauge / battery-capacity driver implementing a software capacity-estimation state machine on top of the chip’s coulomb counter, voltage readings, temperature/battery-info tables, and charger status.

Important symbols/configuration:
- `struct ab8500_fg` stores measurement state, coulomb-counter control, algorithm state machines, capacity history/filtering, completions for instant-current reads, sysfs state, and work items.
- State machines:
  - `enum ab8500_fg_discharge_state`
  - `enum ab8500_fg_charge_state`
  - `enum ab8500_fg_calibration_state`
- Capacity/filter helpers: `ab8500_fg_add_cap_sample()`, `ab8500_fg_fill_cap_sample()`, `ab8500_fg_clear_cap_samples()`, scaling logic in `ab8500_fg_calculate_scaled_capacity()`.
- Measurement/control core:
  - `ab8500_fg_coulomb_counter()` enables/programs/stops the CC.
  - `ab8500_fg_inst_curr_start()/finalize()/blocking()` run the two-step instant-current measurement using `CCEOC`.
  - `ab8500_fg_acc_cur_work()` reads accumulated charge/average current.
- Capacity algorithms:
  - `ab8500_fg_algorithm_charging()`
  - `ab8500_fg_algorithm_discharging()`
  - `ab8500_fg_algorithm_calibrate()`
- Battery modeling uses `power_supply_batinfo_ocv2cap()`, optional `vbat2ri`/`temp2ri`, and DT `line-impedance-micro-ohms`.
- Custom sysfs surface:
  - kobject `battery/charge_full` and `battery/charge_now`
  - AB8505-specific power-cut control files on the power-supply device.

Dependencies:
- ABX500 register API and AB8500 RTC/GAS_GAUGE/CHARGER blocks.
- IIO channel `main_bat_v`.
- Battery info and thresholds via `ab8500_bm_data`, `ab8500_bm_of_probe()`, and `power_supply_battery_info`.
- Power-supply framework for both exported battery PSY and external charger/battery notifications.
- Component framework: this driver is a component bound by the charger master.

Integration role:
- Provides the battery `power_supply` (`ab8500_fg`) for the AB8500 subsystem.
- Tracks charger state through `external_power_changed`, reacting to battery/charger status changes from sibling supplies.
- Exposes primary battery metrics to userspace and other kernel clients, while relying on the charger driver to orchestrate subsystem startup.

Risks:
- Algorithm complexity is high: charge/discharge/recovery/init/calibration modes interact with filtered voltage and coulomb counter readouts.
- Many heuristics are encoded in platform battery-management data; incorrect tables or thresholds can destabilize estimates.
- Instant-current measurement uses IRQ/completion choreography and leaves `cc_lock` held across phases; misuse can deadlock or skew timing.
- Sysfs writes can force capacity values and reinitialize the algorithm, which is useful for testing but increases state-space complexity.

Study notes:
- Read this as two subsystems: hardware measurement plumbing first, then the capacity state machine.
- `ab8500_fg_check_capacity_limits()` is the main “publish/coerce” gate; it clamps monotonicity, handles full/low-battery overrides, and triggers notifications.
- The driver is optimized for imperfect hardware reality: recovery mode, load compensation, and scaling are all user-visible behavior shapers.

## `sources/bpf-next/drivers/power/supply/acer_a500_battery.c`
Purpose: Simple battery-gauge driver for the Acer Iconia Tab A500 that reads battery metrics from an embedded-controller regmap and exposes them through the power-supply class.

Important symbols/configuration:
- `ec_data[]` maps EC register offsets to power-supply properties.
- `struct a500_battery` holds delayed polling work, the PSY, the parent `regmap`, and cached capacity.
- `a500_battery_get_property()` handles property translation; `STATUS` is derived, `TECHNOLOGY` is fixed Li-ion, and the rest are read from the EC.
- `a500_battery_unit_adjustment()` converts EC units to power-supply units:
  - capacity-related current/voltage/design-capacity multiplied by 1000
  - temperature converted from tenths Kelvin to tenths Celsius by subtracting `2731`
  - presence coerced to boolean.
- Polling loop `a500_battery_poll_work()` refreshes capacity every 30 seconds and emits `power_supply_changed()` on change.

Dependencies:
- Parent-provided `regmap` named `"KB930"`.
- Power-supply core and `power_supply_am_i_supplied()` for charge/discharge status.
- Delayed work and PM hooks for periodic refresh.

Integration role:
- Thin adapter between the EC firmware interface and the kernel battery class.
- Uses the parent device’s firmware node for battery metadata via `psy_cfg.fwnode`.

Risks:
- No locking around cached `capacity`; probably acceptable for a tiny driver, but it is unsynchronized shared state.
- `get_property()` returns `-ENODATA` for any register-read failure, including transient EC issues; callers get no stale fallback.
- Presence is inferred from design-capacity register semantics, which is device-specific.

Study notes:
- This is a minimal reference driver: easy to compare against more complex PMIC-backed drivers.
- Behavior is intentionally poll-based rather than IRQ-driven; the only cached value is capacity, because status depends on current supply state.

## `sources/bpf-next/drivers/power/supply/act8945a_charger.c`
Purpose: Charger-status driver for the Active-semi ACT8945A PMIC, exposing charger/battery state derived from charger status/state/config registers plus two GPIOs.

Important symbols/configuration:
- Register definitions for `ACT8945A_APCH_CFG/STATUS/CTRL/STATE` and bitfields drive the entire implementation.
- `struct act8945a_charger` stores PSY descriptor/runtime state, regmap, a work item, and optional GPIOs:
  - `lbo_gpio` for low-battery output
  - `chglev_gpio` for charge-current-level selection.
- Property helpers:
  - `act8945a_get_charger_state()`
  - `act8945a_get_charge_type()`
  - `act8945a_get_battery_health()`
  - `act8945a_get_capacity_level()`
  - `act8945a_get_current_max()`
- `act8945a_charger_config()` reads DT properties to program OVP threshold and timeout fields while preserving `APCH_CFG_SUSCHG`.
- Dynamic `power_supply_desc.type` is updated by `act8945a_set_supply_type()` to `MAINS`, `USB`, or `BATTERY` based on charger state.

Dependencies:
- Parent-provided `regmap`.
- Optional GPIO descriptors and IRQs for low-battery/current-level changes.
- DT properties:
  - `active-semi,input-voltage-threshold-microvolt`
  - `active-semi,precondition-timeout`
  - `active-semi,total-timeout`
  - GPIOs `active-semi,lbo` and `active-semi,chglev`.

Integration role:
- Exposes a single PSY representing charger/battery-source behavior of the ACT8945A.
- Responds to PMIC IRQ plus optional GPIO IRQs by scheduling `act8945a_work()` and emitting `power_supply_changed()`.

Risks:
- `gpiod_get_value()` is called unconditionally in `act8945a_get_capacity_level()` and `act8945a_get_current_max()`; if the optional GPIOs are absent, behavior depends on gpiolib’s NULL handling assumptions.
- Runtime mutation of `desc.type` is unusual; consumers that cache type might not expect it to change.
- Health/status logic is encoded from several registers and may be sensitive to undocumented PMIC behavior.

Study notes:
- The driver is mostly a register-decoding layer; start from property helpers, then configuration/probe, then IRQ/work flow.
- The current-limit reporting is not programmable here; it infers limits from PMIC mode plus `chglev` pin state.

## `sources/bpf-next/drivers/power/supply/adc-battery-helper.c`
Purpose: Generic helper for simple ADC-backed batteries/fuel gauges that can measure voltage/current accurately but lack full autonomous capacity estimation. It synthesizes status, OCV, and capacity using moving averages and battery-info OCV tables.

Important symbols/configuration:
- Public property set: `adc_battery_helper_properties[]` exposes `STATUS`, `VOLTAGE_NOW`, `VOLTAGE_OCV`, `CURRENT_NOW`, `CAPACITY`, and optional always-present `PRESENT`/`SCOPE`.
- Core worker `adc_battery_helper_work()`:
  - fetches synchronized `volt_uv`/`curr_ua` via driver callback
  - estimates OCV as `volt - current * internal_resistance`
  - maintains moving-average OCV and internal-resistance windows
  - derives `supplied`, `status`, and `capacity`
  - reschedules with shorter startup cadence (`INIT_POLL_TIME`) then steady-state cadence (`POLL_TIME`).
- `adc_battery_helper_get_status()` uses current hysteresis plus supply/full detection (`charge_finished` GPIO or OCV near full voltage).
- `adc_battery_helper_get_property()` avoids reentrancy with a mutex and sometimes re-reads live voltage/current via callback.
- `adc_battery_helper_init()` validates required battery-info fields:
  - `factory_internal_resistance_uohm`
  - `constant_charge_voltage_max_uv`
  - non-empty `ocv_table`.

Dependencies:
- Driver-supplied callback `adc_battery_helper_get_func` for near-simultaneous voltage/current sampling.
- Power-supply battery-info tables and `power_supply_batinfo_ocv2cap()`.
- Optional `charge_finished` GPIO.
- Delayed work on `system_percpu_wq`, `devm_mutex_init()`, `devm_delayed_work_autocancel()`.

Integration role:
- Shared library/helper, not a standalone driver.
- Intended to be embedded as the first member of a driver-private struct so the helper’s callbacks can be used directly as PSY and PM methods.

Risks:
- Capacity estimation assumes ambient temperature fixed at 25 C and simplistic internal-resistance adaptation; accuracy depends heavily on real battery behavior.
- Internal resistance learning ignores outliers outside 2/3..4/3 of current average; this stabilizes estimates but can lag actual battery aging/temperature shifts.
- `get_property()` mixes cached OCV/capacity with live voltage/current, so properties are not guaranteed to be from a single sample instant.

Study notes:
- This file is the algorithm; the paired header is the integration contract.
- The helper is designed for “good enough” system batteries, not precision fuel-gauging under all temperatures/load transients.

## `sources/bpf-next/drivers/power/supply/adc-battery-helper.h`
Purpose: Public interface for the ADC battery helper, defining the embedding contract, callback type, state struct, property count, and exported helper APIs.

Important symbols/configuration:
- `ADC_BAT_HELPER_MOV_AVG_WINDOW_SIZE` is fixed at 8 and shapes both OCV and internal-resistance moving averages.
- `typedef adc_battery_helper_get_func` requires a single function that returns voltage and current together, minimizing sample skew.
- `struct adc_battery_helper` contains:
  - PSY pointer, optional `charge_finished` GPIO
  - delayed work and mutex
  - callback pointer
  - moving-average state for OCV/internal resistance
  - cached voltage/current/capacity/status/supplied state.
- `ADC_HELPER_NUM_PROPERTIES` must match the C file’s exported property array; a static assertion in the implementation enforces it.
- API surface:
  - `adc_battery_helper_init()`
  - `adc_battery_helper_get_property()`
  - `adc_battery_helper_external_power_changed()`
  - `adc_battery_helper_suspend()`
  - `adc_battery_helper_resume()`.

Dependencies:
- Forward declarations for `struct power_supply` and `struct gpio_desc`; includes mutex/workqueue definitions.

Integration role:
- This header is the reuse boundary for battery drivers embedding the helper.
- The comment explicitly requires `struct adc_battery_helper` to be the first member of the driver struct if direct callback casting is used.

Risks:
- The “first member” requirement is easy to violate and would break `dev_get_drvdata()` / `power_supply_get_drvdata()` casting assumptions silently.
- The struct exposes mutable internal fields; callers are expected to treat it as helper-private despite no strict encapsulation.

Study notes:
- Read the header comments carefully before integrating; they encode the intended usage pattern better than the types alone.
- The callback design is the key constraint: helper quality depends on the driver returning close-in-time voltage/current pairs.

## `sources/bpf-next/drivers/power/supply/adp5061.c`
Purpose: I2C power-supply driver for the Analog Devices ADP5061 programmable linear battery charger, exposing charger configuration and status through standard power-supply properties.

Important symbols/configuration:
- Large register/bitfield block defines writable charger parameters and readable status/fault state.
- Lookup tables convert between human units and register indices:
  - `adp5061_in_current_lim`
  - `adp5061_vmin`
  - `adp5061_const_chg_vmax`
  - `adp5061_const_ichg`
  - `adp5061_vmax`
  - `adp5061_prechg_current`
  - `adp5061_iend`
- `struct adp5061_state` holds I2C client, regmap, and registered PSY.
- Core helpers:
  - `adp5061_get_status()` bulk-reads adjacent status registers.
  - paired get/set functions for input current, voltage thresholds, constant charge current/voltage, precharge current, weak-charge threshold, and termination current.
  - `adp5061_get_chg_type()`, `adp5061_get_charger_status()`, `adp5061_get_battery_status()` decode PSY-facing enums.
- `adp5061_props[]` includes both configuration properties and status properties; `adp5061_prop_writeable()` marks the tunable ones as writable.
- Static PSY descriptor `adp5061_desc` is type `POWER_SUPPLY_TYPE_USB`.

Dependencies:
- I2C client + regmap over 8-bit registers/values.
- Power-supply framework with read/write property support.
- No IRQ, DT parsing, or workqueue logic is visible here; this is a direct register interface.

Integration role:
- Presents the ADP5061 charger as a configurable power-supply device, likely for charger manager/userspace tuning and monitoring.
- Uses `regmap_bulk_read()` for the adjacent status registers, keeping status sampling coherent.

Risks:
- Several field-extraction macros are named like setters (`..._MODE`) and are reused for reading; this works only because masks/shifts align, but it is easy to misread.
- `adp5061_get_chg_type()` falls back to `POWER_SUPPLY_STATUS_UNKNOWN` instead of a `POWER_SUPPLY_CHARGE_TYPE_*` value on out-of-range status, which is semantically suspicious.
- No explicit range rejection for many setters; values are clamped down to nearest supported table entry rather than rejected.

Study notes:
- Best read as a table-driven register codec: lookup tables first, then per-property get/set helpers, then descriptor/probe.
- The driver exposes a fairly rich writable PSY interface compared with simpler charger drivers in this set.

## `sources/bpf-next/drivers/power/supply/apm_power.c`
Purpose: Legacy APM-emulation bridge that derives `apm_power_info` from the modern power-supply class by selecting a “main battery” and synthesizing APM-style line status, battery status, battery life, and remaining time.

Important symbols/configuration:
- Global state: `main_battery` guarded by `apm_mutex`.
- Battery selection:
  - `find_main_battery()` iterates all power supplies via `power_supply_for_each_psy()`.
  - Prefers batteries with `desc->use_for_apm`, otherwise chooses the largest by charge or energy capacity.
- Estimation helpers:
  - `calculate_capacity()` tries energy, then charge, then voltage based percentages.
  - `calculate_time()` / `do_calculate_time()` estimate minutes to full/empty from current and full/empty/now properties.
- `apm_battery_apm_get_power_status()` is the exported APM callback: maps power-supply properties into `struct apm_power_info` fields.

Dependencies:
- Power-supply core properties across batteries.
- APM emulation hook `apm_get_power_status` from `linux/apm-emulation.h`.

Integration role:
- Kernel compatibility shim for old APM userspace expectations on top of the generic power-supply subsystem.
- It does not register a power supply; it installs a global callback during module init.

Risks:
- Heuristic battery selection can be wrong on multi-battery systems, especially when charge- and energy-based maxima disagree.
- Time/capacity calculations assume property consistency and can produce rough estimates when only voltage-backed data exists.
- Global singleton design means one chosen battery drives all APM output.

Study notes:
- This is infrastructure glue, not hardware control.
- The file is valuable mainly for understanding how the power-supply class can be reduced to legacy abstractions and which properties are considered interchangeable fallbacks.
