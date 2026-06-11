# Research: sources/bpf-next/drivers/powercap/idle_inject.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/bpf-next/drivers/power/supply/surface_charger.c`
- Purpose/integration: SSAM-backed `POWER_SUPPLY_TYPE_MAINS` driver for 7th-gen Surface AC state; probes matched `SSAM_SDEV(BAT, SAM, 0x01, 0x01)`, registers `ADP1`, and wires SAM battery events into `power_supply_changed()`.
- Key points/risks: `spwr_ac_device` caches `__le32 state` behind `lock`; `ssam_bat_get_sta` gates device presence and `ssam_bat_get_psrc` drives `POWER_SUPPLY_PROP_ONLINE`. Notifier accepts adapter events from any target/instance by design, and `get_property()` refreshes hardware state synchronously, so reads can fail or block on SAM transport.

## `sources/bpf-next/drivers/power/supply/test_power.c`
- Purpose/integration: synthetic test module that registers three supplies (`test_ac`, `test_battery`, `test_usb`) plus an optional `power_supply_ext`; exposes mutable module parameters to emulate charge, voltage, current, presence, health, and extension behavior.
- Key points/risks: battery descriptor exercises writable `CHARGE_BEHAVIOUR` and `CHARGE_TYPES` bitmasks against `psy->desc` capability fields; `test_power_configure_battery_extension()` dynamically registers extension properties such as manufacture year and temp max. Study the parameter plumbing carefully: several `param_get_*` helpers map through `map_ac_online` instead of the matching map, which looks inconsistent and may return wrong strings.

## `sources/bpf-next/drivers/power/supply/tps65090-charger.c`
- Purpose/integration: platform charger driver for TI TPS65090 exposing AC presence as a mains power-supply; relies on MFD register helpers from `<linux/mfd/tps65090.h>`, device-tree flag `ti,enable-low-current-chrg`, and either IRQ-driven or polling detection.
- Key points/risks: `tps65090_config_charger()` optionally writes low-current config and unmasks `TPS65090_VACG`; ISR reads status/interrupt registers, enables charging, updates `ac_online`, clears interrupts, and notifies only on edge changes. Polling fallback sets `passive_mode=true` after spawning the thread, so earlier config writes still happen; also the ISR keys AC-online mostly off `intrsts & TPS65090_VACG`, not `status1`.

## `sources/bpf-next/drivers/power/supply/tps65217_charger.c`
- Purpose/integration: TPS65217 mains charger driver registering `tps65217-charger`; configures charger NTC mode, monitors USB/AC presence via two IRQs or a polling kthread, and enables charging when `TPS65217_STATUS_ACPWR|USBPWR` are present.
- Key points/risks: `tps65217_enable_charging()` sets `CHG_EN` only when offline; `tps65217_charger_irq()` reads `STATUS` and `CHGCONFIG0`, updates `online`, and emits `power_supply_changed()` on state transitions. Probe returns early in polling mode without an initial explicit state check, so initial `online` may lag until first poll.

## `sources/bpf-next/drivers/power/supply/twl4030_charger.c`
- Purpose/integration: substantial TWL4030/TPS65950 charger-control driver exposing both AC and USB supplies, integrating TWL I2C registers, OTG/USB PHY notifications, optional IIO VAC sensing, sysfs `mode`, backup-battery charging, and dynamic current-limit programming.
- Key points/risks: core logic is `twl4030_charger_update_current()`, which selects AC vs USB current path, toggles `CGAIN`, programs charge thresholds and current-reference registers, and coordinates delayed USB current ramping via `current_worker`. Risk areas are high: many magic register sequences/keys, several ignored write return values, dual charging modes (`AUTO`/`LINEAR`), and subtle semantics in `INPUT_CURRENT_LIMIT` reporting where AC/USB active-path inversion requires careful reading.

## `sources/bpf-next/drivers/power/supply/twl4030_madc_battery.c`
- Purpose/integration: simple battery gauge using TWL4030 MADC/IIO channels (`temp`, `ichg`, `vbat`) plus platform calibration tables to estimate capacity, charge, temp, and time-to-empty; exports `twl4030_battery`.
- Key points/risks: `twl4030_madc_bat_voltscale()` chooses charging vs discharging calibration arrays and linearly interpolates capacity; probe sorts both calibration arrays before use. There is no visible validation of `pdata` or calibration sentinel layout before sorting/indexing, so malformed platform data can break interpolation.

## `sources/bpf-next/drivers/power/supply/twl6030_charger.c`
- Purpose/integration: USB charger driver for TWL6030/TWL6032; uses OF match data to distinguish extended current-range support, consumes battery info from the power-supply core, optionally measures `vusb` via IIO, and refreshes the charger watchdog periodically.
- Key points/risks: `twl6030_enable_usb()` rewrites multiple charger registers each time to defend against hardware resetting to conservative defaults, while `twl6030_config_cinlimit_reg()` encodes current-limit ranges differently for 6030 vs 6032. Validation around `constant_charge_voltage_max_uv/current_max_ua/charge_term_current_ua` is strict, but the voltage lower-bound check uses `350000` rather than `3500000`, which is notable when reviewing correctness.

## `sources/bpf-next/drivers/power/supply/ucs1002_power.c`
- Purpose/integration: I2C/regmap driver for Microchip UCS1002 exposing a USB power-supply plus a fixed 5 V regulator; supports current measurement, accumulated charge, current limit control, USB charging-mode selection, presence, and health IRQs.
- Key points/risks: power-supply writes map `CURRENT_MAX` to ILIMIT register values and `USB_TYPE` to switch active-mode bits; `health_poll` interprets alert status into `POWER_SUPPLY_HEALTH_*` and notifies sysfs. Study the interaction between `output_disable`, regulator enable/disable wrappers, and `set_max_current(0)`: regulator state can intentionally diverge from consumer enable requests until a nonzero budget is restored.

## `sources/bpf-next/drivers/power/supply/ug3105_battery.c`
- Purpose/integration: uG3105 battery monitor driver built around `adc-battery-helper`; it starts the chip, converts raw voltage/current registers using sense-resistor-derived scale factors, and delegates most property handling to helper callbacks.
- Key points/risks: visible functionality intentionally ignores the coulomb counter and instead reports only ADC-based instantaneous voltage/current through `ug3105_get_voltage_and_current_now()`. PM hooks stop/start the chip around helper suspend/resume; scaling depends on optional `upisemi,rsns-microohm`, so wrong board data directly skews current reporting.

## `sources/bpf-next/drivers/power/supply/wilco-charger.c`
- Purpose/integration: small Wilco EC charge-control shim exposing charge mode plus start/end thresholds through the power-supply class and EC property IDs `0x0710`..`0x0712`.
- Key points/risks: conversion helpers map between EC-specific `enum charge_mode` and `POWER_SUPPLY_PROP_CHARGE_TYPE`; setters validate threshold ranges (`50..95`, `55..100`) before calling Wilco EC byte-property accessors. `property_is_writeable()` returns true for all properties unconditionally, relying on the set callback to reject unsupported IDs.

## `sources/bpf-next/drivers/power/supply/wm831x_backup.c`
- Purpose/integration: WM831x backup-battery supply/charger driver; reads backup charger state and backup-battery voltage, and optionally programs charger behavior from `wm831x_pdata->backup`.
- Key points/risks: `wm831x_config_backup()` assembles register bits for enable/mode/voltage/current limits, unlocks protected registers, and writes `WM831X_BACKUP_CHARGER_CONTROL`; invalid platform values only log errors and continue. Presence is inferred from `WM831X_BKUP_CHG_STS`, which is really charging status, so “battery present” here is weaker than actual detection.

## `sources/bpf-next/drivers/power/supply/wm831x_power.c`
- Purpose/integration: WM831x PMU power-supply driver registering wall, USB, and optional battery supplies; configures battery charging from platform data, handles PMIC IRQs for source/battery events, and listens to USB PHY current-limit notifications.
- Key points/risks: battery health/type/status come from charger/system-status registers, while `wm831x_usb_limit_change()` maps notifier mA limits to `WM831X_USB_ILIM_MASK`. IRQ management is manual `request_threaded_irq/free_irq` rather than devm, so review unwind paths carefully; also `snprintf()` for battery/USB names uses `sizeof(power->wall_name)` repeatedly, which is safe here only because the arrays are same size.

## `sources/bpf-next/drivers/power/supply/wm8350_power.c`
- Purpose/integration: WM8350 combined AC/USB/battery driver plus charger policy application and charger-state sysfs file; determines active supply source from multiple PMIC state/override registers and reconfigures fast/trickle limits according to a `wm8350_charger_policy`.
- Key points/risks: charger IRQ handler is central, reacting to charger lifecycle events and external supply feedback, and may re-run `wm8350_charger_config()` before notifying all supplies. Study notes: there is little probe-time error checking around `wm8350_init_charger()` and several behavior decisions depend on opaque platform policy fields/macros from the WM8350 MFD headers.

## `sources/bpf-next/drivers/power/supply/wm97xx_battery.c`
- Purpose/integration: platform-data-driven WM97xx battery monitor using WM97xx AUX ADC channels and an optional GPIO charging indicator; dynamically builds the property list based on available pdata fields and exports one battery supply.
- Key points/risks: global statics (`bat_work`, `charge_gpiod`, `bat_psy`, `prop`, `bat_status`) make the implementation effectively single-instance; `external_power_changed()` and GPIO IRQ both funnel into workqueue-based status refresh. This design is simple but unsuitable for multiple devices and relies heavily on valid `wm97xx_batt_pdata`.

## `sources/bpf-next/drivers/powercap/Kconfig`
- Purpose/integration: configuration entry point for the generic powercap subsystem and its in-tree clients: Intel RAPL (MSR/TPMI), idle injection, ARM SCMI powercap, and DTPM with optional CPU/devfreq backends.
- Key points/risks: `POWERCAP` gates the submenu; `INTEL_RAPL_CORE` is hidden and selected by frontends, `IDLE_INJECT` depends on `CPU_IDLE`, `ARM_SCMI_POWERCAP` on `ARM_SCMI_PROTOCOL`, and `DTPM*` depends on OF plus energy-model/SMP where relevant. No defaults beyond `IDLE_INJECT default n`.

## `sources/bpf-next/drivers/powercap/Makefile`
- Purpose/integration: object selection for the powercap subsystem, keyed directly off the Kconfig symbols in this directory.
- Key points/risks: `powercap_sys.o` is built with `CONFIG_POWERCAP`; DTPM core/backends, Intel RAPL variants, idle injection, and ARM SCMI powercap are compiled independently. Study note: `INTEL_RAPL_CORE` produces `intel_rapl_common.o`, so frontend drivers share common code rather than building it twice.

## `sources/bpf-next/drivers/powercap/arm_scmi_powercap.c`
- Purpose/integration: SCMI protocol frontend that maps firmware-advertised powercap domains into Linux `powercap` zones/constraints under control type `"arm-scmi"`; supports measurement, enable/disable, power-cap setting, and PAI time window management.
- Key points/risks: each `scmi_powercap_zone` wraps SCMI domain metadata and registers recursively from roots downward while tracking `height` so teardown can run leaf-first. Unsupported “abstract power scale” domains are marked invalid and only safely skipped if leaves; failure to register a non-leaf invalid/internal node aborts and unregisters everything.

## `sources/bpf-next/drivers/powercap/dtpm.c`
- Purpose/integration: core Dynamic Thermal Power Management framework built on powercap; creates hierarchical virtual/leaf zones, propagates power limits downward by child weight, aggregates live power upward, and exposes one `"dtpm"` control type.
- Key points/risks: `dtpm_register()` only allows a single root and forbids leaf-ops on parent nodes; `__set_power_limit_uw()` distributes limits proportionally using fixed-point weights and preserves exact min/max boundary restores. Tree construction from `struct dtpm_node` tolerates missing backend branches by warning and continuing, so resulting hierarchies may be partial rather than all-or-nothing.

## `sources/bpf-next/drivers/powercap/dtpm_cpu.c`
- Purpose/integration: CPU DTPM backend using Energy Model + cpufreq QoS; each performance domain becomes a DTPM leaf whose power range comes from EM perf states and whose cap is enforced via `FREQ_QOS_MAX`.
- Key points/risks: `set_pd_power_limit()` chooses the highest perf state not exceeding the requested domain power and updates the related policy QoS request; live power is estimated from current frequency and scheduler utilization scaling across online CPUs in the EM span. Hotplug support is explicit and timing-sensitive, using different CPUHP states for online vs offline so online-mask-based power accounting stays consistent.

## `sources/bpf-next/drivers/powercap/dtpm_devfreq.c`
- Purpose/integration: devfreq DTPM backend using Energy Model and devfreq statistics; registers a leaf per matched devfreq device-node and applies caps through `DEV_PM_QOS_MAX_FREQUENCY`.
- Key points/risks: `get_pd_power_uw()` normalizes `devfreq->last_status` busy/total time into a 1024-based load factor and scales the matching EM state power; `update_pd_power_uw()` derives min/max directly from the EM table. Setup will auto-register an EM via `dev_pm_opp_of_register_em()` if missing, but failure there silently causes the DTPM branch to be skipped by higher-level hierarchy creation.

## `sources/bpf-next/drivers/powercap/dtpm_subsys.h`
- Purpose/integration: tiny header declaring DTPM backend ops and constructing the compile-time `dtpm_subsys[]` list from `CONFIG_DTPM_CPU` and `CONFIG_DTPM_DEVFREQ`.
- Key points/risks: the array definition lives in the header, so it relies on being included in a single translation unit (`dtpm.c`) to avoid multiple-definition issues. It is the dispatch table used for hierarchy setup plus optional init/exit hooks.
