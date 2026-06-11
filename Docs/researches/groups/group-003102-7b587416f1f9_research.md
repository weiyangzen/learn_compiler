## `sources/bpf-next/drivers/power/supply/axp20x_ac_power.c`
- Purpose: OF-platform power-supply driver for AC input on AXP20x, AXP22x, and AXP813 PMICs; exposes ACIN state and, on some variants, AC voltage/current and path-control knobs.
- Important symbols/configuration: `struct axp20x_ac_power` holds `regmap`, `power_supply`, optional IIO channels, and a flexible IRQ array; `AXP20X_PWR_STATUS_*` bits drive `HEALTH/PRESENT/ONLINE`; AXP813 adds `AXP813_ACIN_PATH_CTRL` decoding for `ONLINE`, `VOLTAGE_MIN`, and `INPUT_CURRENT_LIMIT`.
- Dependencies: power-supply core, regmap, parent `axp20x_dev`, optional IIO channels `"acin_v"` / `"acin_i"`, OF match data via `struct axp_data`, and named platform IRQs (`ACIN_PLUGIN`, `ACIN_REMOVAL`).
- Integration role: `probe()` binds to an MFD child, registers the `power_supply`, then requests virqs from the parent regmap-IRQ controller; suspend/resume keep only the plugin IRQ wake-capable.
- Risks/study notes: unit conversions are manual (IIO mV/mA to power-supply uV/uA); AXP813 setters accept only narrow encoded ranges; `ONLINE` on AXP813 is a combined interpretation of status bits plus `ACIN_PATH_SEL`, so “available” and “enabled” are intentionally distinct.

## `sources/bpf-next/drivers/power/supply/axp20x_battery.c`
- Purpose: battery/charger power-supply driver for AXP209/221/717/813, with per-variant register decoding for status, capacity, charge current, voltage limits, and charger enable.
- Important symbols/configuration: `struct axp_data` centralizes charge-current scaling (`ccc_scale`, `ccc_offset`), max-voltage helpers, IIO setup, and DT battery-info application; older chips use `AXP20X_CHRG_CTRL1`, AXP717 uses separate CV/current/fault registers and optional `"x-powers,no-thermistor"` handling.
- Dependencies: regmap, power-supply core, IIO channels (`batt_v`, `batt_chrg_i`, `batt_dischrg_i`), OF match data, and `power_supply_get_battery_info()` for DT/fwnode battery characteristics.
- Integration role: `probe()` allocates the battery context, configures variant-specific IIO channels, registers the battery supply, then optionally applies battery info to hardware limits/current settings.
- Risks/study notes: semantics differ by family, especially AXP717 where `HEALTH` clears latched fault bits on read and `CONSTANT_CHARGE_CURRENT_MAX` maps to the programmed current rather than a purely descriptive ceiling; the final probe step always calls `axp20x_get_constant_charge_current()`, which is notable because AXP717 has its own getter path.

## `sources/bpf-next/drivers/power/supply/axp20x_usb_power.c`
- Purpose: USB/VBUS power-supply driver for AXP192/202/221/223/717/813, exposing cable presence, online state, input current limit, voltage limit, optional ADC readings, and USB BC1.2 type where supported.
- Important symbols/configuration: `struct axp_data` describes per-variant power-supply descriptors, IRQ name sets, current-limit tables, optional `regmap_field`s, polling behavior, and ADC/IIO configuration callbacks; `struct axp20x_usb_power` keeps cached status plus a debounced `delayed_work`.
- Dependencies: parent `axp20x_dev`, regmap/regmap-field, power-supply core, optional IIO channels (`vbus_v`, `vbus_i`) or raw ADC helpers, named platform IRQs, and device properties like `input-current-limit-microamp`.
- Integration role: `probe()` allocates optional bitfields, enables VBUS monitoring / USB BC detection when available, registers the power supply, wires regmap-backed virqs, and starts polling on variants where offline VBUS state is unreliable without it.
- Risks/study notes: current-limit tables contain `-1` placeholders and are read back verbatim through `INPUT_CURRENT_LIMIT`; AXP813/AXP288-style “disable VBUS” semantics differ from older AXP20x/22x hardware and are explicitly gated before exposing writable `ONLINE`; BC1.2 detection is intentionally disabled before manual current-limit writes to avoid hardware races.

## `sources/bpf-next/drivers/power/supply/axp288_charger.c`
- Purpose: x86/ACPI-oriented charger driver for the AXP288 PMIC, with USB charger-current selection, OTG/vbus-path control, extcon-based charger-type handling, and a cached power-supply view.
- Important symbols/configuration: `struct axp288_chrg_info` combines regmap state, charger caches, mutex protection, OTG notifier/work, and charger-type notifier/work; helpers such as `axp288_charger_set_cc()`, `_set_cv()`, `_set_vbus_inlmt()`, and `_enable_charger()` write directly to AXP20x charger registers.
- Dependencies: ACPI quirk helpers, IOSF MBI P-unit access blocking, extcon for charger-type and USB-host notifications, DMI quirks, parent `axp20x_dev` regmap/regmap-IRQ, and power-supply core.
- Integration role: `probe()` only binds on systems where native Linux drivers should replace ACPI AC/battery handling, initializes charger hardware policy, registers one USB-type power supply, subscribes to extcon events, and requests a bank of charger interrupts.
- Risks/study notes: behavior is heavily platform-specific, especially the HP Pavilion x2 Type-C DMI workaround that forces 3 A input current and re-enables the VBUS path; property reads are cache-based with a 60-second refresh window unless IRQs/extcon events invalidate the cache.

## `sources/bpf-next/drivers/power/supply/axp288_fuel_gauge.c`
- Purpose: AXP288 battery fuel-gauge driver exposing capacity, voltage, OCV, current, charge counters, and low-capacity alert threshold on x86 platforms.
- Important symbols/configuration: `struct axp288_fg_info` caches register-derived measurements and IIO raw readings; `no_current_sense_res` module parameter removes current/coulomb-counter properties and changes the capacity source to OCV-capacity registers.
- Dependencies: ACPI quirk helpers, DMI no-battery blacklist, IOSF MBI access serialization, parent `axp20x_dev` regmap/regmap-IRQ, globally named IIO channels (`axp288-chrg-curr`, `axp288-chrg-d-curr`, `axp288-batt-volt`), and power-supply core.
- Integration role: `probe()` rejects systems where AXP288 battery support should not be active, acquires IIO channels manually (not device-mapped), reads initial firmware-programmed gauge settings, registers the battery power supply, and attaches threaded IRQs that just invalidate caches and notify userspace.
- Risks/study notes: cached values refresh at most once per minute unless invalidated; `pwr_op` is only loaded during initial register read and later `PRESENT` answers reuse that cached field; the static `fuel_gauge_desc.num_properties` is mutated when `no_current_sense_res` is set, which is worth remembering if studying multi-instance behavior.

## `sources/bpf-next/drivers/power/supply/bd71828-power.c`
- Purpose: combined AC-input and battery power-supply driver for ROHM BD71815, BD71828, and BD72720 PMICs, with a register-map abstraction over variant differences.
- Important symbols/configuration: `struct pwr_regs` is the core portability layer mapping per-chip register addresses/masks; `struct bd71828_power` stores function pointers for temperature conversion and battery-insert detection plus current scaling derived from the sense resistor property.
- Dependencies: parent MFD regmap (`"wrap-map"` for BD72720), power-supply core, firmware property `rohm,charger-sense-resistor-micro-ohms`, and many named platform IRQs mapped to small `power_supply_changed()` handlers.
- Integration role: `probe()` selects variant tables/functions from platform ID data, computes current scaling, runs `bd71828_init_hardware()`, registers separate mains and battery supplies, and then requests all relevant IRQs by name.
- Risks/study notes: the file is register-decoding heavy and correctness depends on `pwr_regs`; battery charge-state mapping is hard-coded from `CHG_STATE` values; notable details visible here include duplicated `POWER_SUPPLY_PROP_HEALTH` in `bd71828_battery_props` and a `bd71815_get_temp()` path that computes a local temperature value but never stores it to `*temp`.

## `sources/bpf-next/drivers/power/supply/bd99954-charger.c`
- Purpose: I2C/regmap charger driver for the ROHM BD99954, exposing charger status plus battery telemetry accessed through the charger IC.
- Important symbols/configuration: `struct bd9995x_device` owns the I2C client, regmap, a large array of `regmap_field *`, initialization data built from DT/battery info, and a cached `bd9995x_state`; `bd9995x_regmap_config` uses paged register windows via `MAP_SET`, 16-bit little-endian values, and explicit readonly/volatile access tables.
- Dependencies: `bd99954-charger.h` for register/field definitions, power-supply core, `linear_range` helpers for property-to-register encoding, device properties `rohm,vsys-regulation-microvolt`, `rohm,vbus-input-current-limit-microamp`, `rohm,vcc-input-current-limit-microamp`, and battery info from `power_supply_get_battery_info()`.
- Integration role: `probe()` builds the regmap and field map, verifies chip ID/revision, registers the power supply early so battery info can be queried, derives encoded init values from firmware properties, hard-resets/reinitializes the chip, caches initial state, and installs one threaded IRQ handler.
- Risks/study notes: the driver intentionally resets and fully reprograms the chip at probe, so bootloader/firmware charger state is not preserved; missing required DT properties are treated as probe failures; the IRQ thread takes a conservative “ack everything relevant, then re-read whole state” approach rather than decoding each interrupt semantically.

## `sources/bpf-next/drivers/power/supply/bd99954-charger.h`
- Purpose: register/bitfield definition header for the BD99954 charger driver; it is effectively the hardware ABI map used by the `.c` file.
- Important symbols/configuration: defines chip IDs, register addresses, interrupt bit masks, charger-state enums, temperature status enums, the large `enum bd9995x_fields`, and `bd9995x_reg_fields[]`, which maps each logical field ID to a concrete register bit range for `regmap_field` access.
- Dependencies: only `linux/regmap.h`; consumed directly by `bd99954-charger.c` for every register read/write and interrupt-mask operation.
- Integration role: this header is the source of truth for paged-register symbolic names and field selectors, enabling the implementation file to stay mostly field-oriented instead of manually masking register values.
- Risks/study notes: because the driver allocates a `regmap_field` for every entry in `bd9995x_reg_fields[]`, any copy/paste error here becomes a runtime logic bug everywhere; this file deserves close review first when investigating unexpected charger behavior or interrupt handling.
