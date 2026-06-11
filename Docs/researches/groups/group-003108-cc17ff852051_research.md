## `sources/bpf-next/drivers/power/supply/mt6360_charger.c`
- Purpose: MediaTek MT6360 charger driver that exposes a `POWER_SUPPLY_TYPE_USB` power supply plus an OTG VBUS regulator, backed by parent `regmap` accesses.
- Important symbols: `struct mt6360_chg_info` holds runtime state; `mt6360_chg_range[]` and `linear_range_*()` translate register selectors to uA/uV values; `mt6360_charger_desc` and `mt6360_otg_rdesc` define the class-facing interfaces.
- Configuration and dependencies: relies on a parent MFD `regmap`, named platform IRQs `attach_i` and `chrdet_ext_evt`, and optional DT property `richtek,vinovp-microvolt` defaulting to 6.5 V.
- Integration role: probe initializes charger policy (`vinovp`, BC1.2 disabled, AICR-based input limit, OTG overcurrent), registers the power-supply device, registers the OTG regulator, then kicks initial charger-detect work.
- Interrupt/workflow model: `mt6360_handle_chrdet_ext_evt()` tracks cable presence via `MT6360_CHRDET_EXT_MASK`, toggles BC1.2 enable in hardware, and updates `psy_usb_type`; `mt6360_pmu_attach_i_handler()` reads BC1.2 classification and emits `power_supply_changed()`.
- Risks and study notes: `mt6360_charger_set_mivr()` writes `MT6360_PMU_CHG_CTRL3` while the getter reads `MT6360_PMU_CHG_CTRL6`, which looks like a register mismatch worth verifying; selector helper return values are mostly ignored, so out-of-range requests silently clamp.

## `sources/bpf-next/drivers/power/supply/mt6370-charger.c`
- Purpose: MT6370 charger/OTG driver with a more structured `regmap_field` abstraction, BC1.2 attach state machine, and MIVR/CFO recovery logic using ADC readings.
- Important symbols: `enum mt6370_chg_reg_field`, `mt6370_chg_fields[]`, and `mt6370_chg_field_get/set()` centralize bitfield access; `struct mt6370_priv` stores `iio` ADCs, workqueue objects, IRQ numbers, and current USB type.
- Configuration and dependencies: depends on parent `regmap`, all IIO ADC channels via `devm_iio_channel_get_all()`, named IRQs `attach_i`, `uvp_d_evt`, `mivr`, optional OTG enable GPIO via `of_parse_cb`, and ordered workqueue execution.
- Integration role: registers a USB power-supply, OTG regulator, IRQ handlers, and background work items; `POWER_SUPPLY_PROP_ONLINE` is used internally to drive attach/detach flow and BC1.2 sequencing.
- Behavior: `bc12_work` enables charger detection or translates detected USB status into `POWER_SUPPLY_USB_TYPE_*`; `mivr_dwork` reads IBUS and toggles `CFO_EN` if MIVR hit occurs at very low bus current.
- Risks and study notes: `F_VMIVR` setter intentionally rounds upward with `linear_range_get_selector_high()` and saturates on error, so requested limits may not round the same way other properties do; attach/BC1.2 flow is stateful and split across IRQs plus workqueue, so ordering bugs are plausible.

## `sources/bpf-next/drivers/power/supply/olpc_battery.c`
- Purpose: OLPC XO battery/AC driver that queries the embedded controller directly and exposes both a mains supply (`olpc_ac`) and a battery supply (`olpc_battery`).
- Important symbols: EC command IDs like `EC_BAT_VOLTAGE`, `EC_BAT_STATUS`, `EC_BAT_EEPROM`; `struct olpc_battery_data` tracks protocol generation and endianness; `ecword_to_cpu()` abstracts firmware byte order.
- Configuration and dependencies: depends on `olpc_ec_cmd()`, OLPC EC wakeup helpers, OF compatibles `olpc,xo1-battery` / `olpc,xo1.5-battery`, and firmware revision probing to choose `new_proto` and `little_endian`.
- Integration role: `olpc_bat_get_property()` maps EC fields into power-supply properties, including status, health, manufacturer, chemistry, voltage/current/temperature, and serial; sysfs adds an `error` attribute and raw EEPROM binary dump.
- Visible policy: XO-1 and XO-1.5 expose different property sets; several values are derived from hardcoded manufacturer/technology tables rather than battery-provided design metadata.
- Risks and study notes: unknown EC error/manufacturer/chemistry codes often return `-EIO`; the static mutable `olpc_bat_desc` is rewritten in probe, which assumes effectively single-instance usage; EEPROM reads are byte-at-a-time and bypass the normal property path.

## `sources/bpf-next/drivers/power/supply/pf1550-charger.c`
- Purpose: NXP PF1550 charger wrapper that exposes separate charger and battery power-supply devices, configures charger registers, and reacts to PF1550 charger IRQs through delayed work.
- Important symbols: `struct pf1550_charger`, helpers like `pf1550_get_charger_state()`, `pf1550_get_battery_health()`, and register-programming helpers `pf1550_set_constant_volt()`, `pf1550_set_min_system_volt()`, `pf1550_set_thermal_regulation_temp()`.
- Configuration and dependencies: depends on parent PF1550 MFD data (`struct pf1550_ddata` and register macros from `<linux/mfd/pf1550.h>`), optional parent properties `nxp,min-system-microvolt` and `nxp,thermal-regulation-celsius`, and `power_supply_get_battery_info()`.
- Integration role: registers `pf1550-charger` and `pf1550-battery`, requests 5 IRQs, logs charger/battery/vbus state transitions in delayed work, and pushes `power_supply_changed()` on VBUS attach/detach.
- Property model: charger supply only advertises `ONLINE`, `MODEL_NAME`, `MANUFACTURER`; battery supply reuses the same getter to expose status/charge type/health/presence plus strings.
- Risks and study notes: `pf1550_reg_init()` comments say mode 2 should be enabled when using a battery, but the code enables it only when `power_supply_get_battery_info()` fails, which looks inverted; most of the driver is policy/config, not measurement-heavy.

## `sources/bpf-next/drivers/power/supply/pm8916_bms_vm.c`
- Purpose: minimalist Qualcomm PM8916 VM-BMS battery driver focused on battery voltage and cached open-circuit voltage rather than full fuel-gauge math.
- Important symbols: `struct pm8916_bms_vm_battery`, FIFO/OCV register definitions, `PM8916_BMS_VM_FIFO_COUNT` fixed at 2 due to a hardware quirk, and suspend/resume mode constants for forcing S3.
- Configuration and dependencies: requires parent `regmap`, a `reg` base address property, a named `fifo` IRQ, and `power_supply_get_battery_info()` so health thresholds can use design min/max voltage.
- Integration role: probe validates peripheral type, programs sample intervals and FIFO size, enables the block, snapshots OCV, registers a battery supply, then updates `vbat_now` from FIFO IRQs.
- Power-supply surface: only `STATUS`, `VOLTAGE_NOW`, `VOLTAGE_OCV`, and `HEALTH` are exposed; status is derived from `power_supply_am_i_supplied()` rather than a charger register.
- Risks and study notes: resume reads cached OCV into `tmp` and updates `last_ocv` before checking `ret`, so failed reads can still refresh stale data; OCV is deliberately invalidated after 180 seconds, so userspace must treat it as boot/suspend-derived data.

## `sources/bpf-next/drivers/power/supply/pm8916_lbc.c`
- Purpose: PM8916 linear battery charger driver that configures charge voltage/current, exposes a USB charger power-supply, and mirrors VBUS presence onto an extcon device.
- Important symbols: `struct pm8916_lbc_charger`, `pm8916_lbc_charger_configure()`, four base-register slots `LBC_CHGR/BAT_IF/USB/MISC`, and charger property set limited to online plus configurable charge limits.
- Configuration and dependencies: requires parent `regmap`, exactly four `reg` values from firmware, DT properties `qcom,fast-charge-safe-voltage` and `qcom,fast-charge-safe-current`, a named `usb_vbus` IRQ, extcon, and battery-info lookup.
- Integration role: probe validates all four peripheral type IDs, programs safe thresholds, disables charger timeout, registers the power-supply and extcon endpoints, seeds online state from `PM8916_INT_RT_STS`, then applies initial configuration from battery info.
- Behavior: VBUS IRQ updates both `chg->online` and `EXTCON_USB`; writable power-supply support is only for `CONSTANT_CHARGE_CURRENT`, which re-runs the charger configuration path.
- Risks and study notes: probe logs but does not return on some serious conditions (`external charger` detection and DT parse failure), so initialization may continue with bad assumptions; current-limit rounding is suspicious because the clamped temporary value is discarded and raw `charge_current_max` is reused.

## `sources/bpf-next/drivers/power/supply/pmu_battery.c`
- Purpose: legacy Apple PMU battery class driver that registers one mains power-supply and up to `PMU_MAX_BATTERIES` battery devices from global PMU state.
- Important symbols: global `pbats[]`, `pmu_ac`, `pmu_get_ac_prop()`, `pmu_bat_get_property()`, and `pmu_bat_get_model_name()` translating PMU battery type flags.
- Configuration and dependencies: tightly coupled to old PMU/ADB core globals like `pmu_power_flags`, `pmu_battery_count`, and `pmu_batteries[]`; this file uses plain `power_supply_register()` rather than devm helpers.
- Integration role: `pmu_bat_init()` creates a synthetic platform device, registers AC first, then allocates per-battery descriptors dynamically and binds each to a power-supply instance.
- Property model: batteries expose status, presence, model name, energy/current/voltage averages, and time-to-empty; unit conversion is mostly m* to u* scaling.
- Risks and study notes: status mapping is coarse (`AC present && not charging` becomes `FULL`); lifetime is entirely manual and global, so this is older infrastructure than the newer platform/devm-based drivers in the same directory.

## `sources/bpf-next/drivers/power/supply/power_supply.h`
- Purpose: private internal header for the power-supply core, not a public driver API header.
- Important symbols: declarations for property helpers, `struct power_supply_ext_registration`, and `power_supply_for_each_extension()` which asserts `extensions_sem` is held before iterating extension registrations.
- Configuration and dependencies: wraps sysfs, LED trigger, and hwmon hooks in `#ifdef CONFIG_*` blocks and provides no-op stubs when those subsystems are disabled.
- Integration role: shared by `power_supply_core.c`, `power_supply_sysfs.c`, `power_supply_hwmon.c`, and `power_supply_leds.c` to coordinate extensions, sysfs groups, hwmon export, and LED trigger updates.
- Risks and study notes: the iteration macro is intentionally lock-sensitive; any caller that forgets to hold `extensions_sem` will trip lockdep in debug builds.

## `sources/bpf-next/drivers/power/supply/power_supply_core.c`
- Purpose: core implementation of the Linux power-supply class: device registration, change propagation, supplier graph handling, extension dispatch, battery-info parsing, hwmon/LED/thermal hookups, and helper APIs.
- Important symbols: `power_supply_changed()` and `power_supply_changed_work()` for event fanout; `__power_supply_get_property()` / `__power_supply_set_property()` for descriptor, battery-info, and extension dispatch; `__power_supply_register()` for class device creation.
- Configuration and dependencies: integrates with sysfs groups, thermal zones, hwmon, LED triggers, OF/fwnode supply graphs, notifier chains, and optional static battery databases (`samsung-sdi-battery.h`).
- Integration role: every driver here eventually reaches this file via `devm_power_supply_register()`; it also parses `monitored-battery` fwnode data into `struct power_supply_battery_info`, making constant design properties available even when the driver itself does not implement them.
- Design details: registration defers the first `power_supply_changed()` until after probe using `deferred_register_work`; `use_cnt`/`initialized` gate property access during setup and teardown; supplier discovery supports both `supplied_to` and `supplied_from` models.
- Risks and study notes: `power_supply_get_battery_info()` is large and policy-heavy, translating DT/fwnode properties into API properties by naming convention; extension dispatch precedes descriptor access, so extension property collisions are explicitly blocked at registration time.

## `sources/bpf-next/drivers/power/supply/power_supply_hwmon.c`
- Purpose: adapter layer that exports selected power-supply properties through the hwmon subsystem with unit conversion and visibility/writeability filtering.
- Important symbols: `struct power_supply_hwmon`, property-mapping helpers like `power_supply_hwmon_to_property()`, `power_supply_hwmon_is_visible()`, and the static `power_supply_hwmon_chip_info`.
- Configuration and dependencies: built behind `CONFIG_POWER_SUPPLY_HWMON`; depends on `power_supply_has_property()` and `power_supply_property_is_writeable()` to expose only valid sensors and writable controls.
- Integration role: `power_supply_add_hwmon_sysfs()` is called from the core during registration and again when extensions change; it registers a devres-managed hwmon device named after the power-supply, with `-` rewritten to `_`.
- Data handling: voltage/current values are converted from micro-units to milli-units for hwmon; temperatures are converted from tenths of Celsius to milli-Celsius; overflow checks are explicit.
- Risks and study notes: only a curated subset of power-supply properties is mirrored, so drivers may expose sysfs properties that never appear in hwmon; write support is intentionally narrower than read support.

## `sources/bpf-next/drivers/power/supply/power_supply_leds.c`
- Purpose: LED trigger integration for power-supply devices, with richer trigger sets for batteries and a simple online/offline trigger for non-battery supplies.
- Important symbols: `struct power_supply_led_trigger`, `power_supply_create_bat_triggers()`, `power_supply_update_bat_leds()`, and `power_supply_update_gen_leds()`.
- Configuration and dependencies: depends on `CONFIG_LEDS_TRIGGERS`, `led_trigger_register()`, and `power_supply_get_property()` for `STATUS` or `ONLINE`.
- Integration role: the core calls `power_supply_create_triggers()` during registration and `power_supply_update_leds()` whenever `power_supply_changed()` processing runs.
- Behavior: battery supplies get five triggers, including `charging`, `full`, blink/full-solid, and orange/green multi-color variants; generic supplies only get `<name>-online`.
- Risks and study notes: LED policy only looks at coarse power-supply state, so more nuanced charger states are lost; allocation is manual `kzalloc`/`kasprintf`, but creation/removal is centrally managed by the core.

## `sources/bpf-next/drivers/power/supply/power_supply_sysfs.c`
- Purpose: sysfs and uevent frontend for the power-supply class, including property enumeration, text formatting/parsing, visibility gating, and extension symlink exposure.
- Important symbols: `struct power_supply_attr`, the large `power_supply_attrs[]` table, `power_supply_format_property()`, `power_supply_store_property()`, and `power_supply_uevent()`.
- Configuration and dependencies: depends on the core property API, extension lock/read path, string helpers, and enum-to-text tables such as `POWER_SUPPLY_STATUS_TEXT` and `POWER_SUPPLY_USB_TYPE_TEXT`.
- Integration role: `power_supply_init_attrs()` materializes per-property device attributes; `power_supply_attr_groups[]` is attached to every power-supply device; uevents emit `POWER_SUPPLY_*=` environment entries for all readable properties.
- Behavior details: enum properties can be read as text, and store paths accept either enum strings or raw integers; `USB_TYPE`, `CHARGE_BEHAVIOUR`, and `CHARGE_TYPES` have special formatting to show available choices.
- Risks and study notes: generic enum stores do not automatically validate against “available values” except in dedicated helpers; uevent generation suppresses `-ENODEV`, `-ENODATA`, and `-EINVAL`, which keeps absent-battery events flowing but can also hide driver gaps.

## `sources/bpf-next/drivers/power/supply/qcom_battmgr.c`
- Purpose: Qualcomm PMIC GLINK battery manager client that exposes battery, USB, wireless, and sometimes AC power-supply devices by proxying requests to remote firmware.
- Important symbols: `struct qcom_battmgr`, request/response structs built around `struct pmic_glink_hdr`, variant-specific descriptors (`sc8280xp_*`, `sm8350_*`, `sm8550_*`, `x1e80100_*`), and callbacks split between SC8280XP-style status/info messages and SM8350-style property RPCs.
- Configuration and dependencies: depends on the auxiliary bus, `pmic_glink`, PDR service state notifications, optional parent OF match data to choose the variant, and parent `nvmem` cells `charge_limit_en`, `charge_limit_end`, `charge_limit_delta` for charge-threshold defaults.
- Integration role: probe registers the appropriate power-supply set for the SoC family, allocates a GLINK client, and requests firmware notifications when the remote battmgr service comes up; supplier relationships mark USB/WLS/AC as supplying `"battery"`.
- Behavior: all RPCs serialize on `battmgr->lock` because concurrent firmware requests can wedge the service; SC8280XP/X1E derive AC/USB/WLS online state from the battery status message, while SM8350/SM8550 fetch each property class explicitly.
- Risks and study notes: `qcom_battmgr_set_charge_start_threshold()` and `_end_threshold()` unconditionally return `0` even if the underlying GLINK request fails, which can hide configuration errors; service availability gates most getters with `-EAGAIN`, and a 1-second completion timeout means firmware stalls surface directly to userspace.
