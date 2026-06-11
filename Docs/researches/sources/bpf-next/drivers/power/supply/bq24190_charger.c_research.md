# Research: sources/bpf-next/drivers/power/supply/bq24190_charger.c

Source group: `group-003103-35ed372b273f`
Grouped report: `Docs/researches/groups/group-003103-35ed372b273f_research.md`

## `sources/bpf-next/drivers/power/supply/bq24190_charger.c`
- Purpose: full-featured bq24190/bq24192/bq24196/bq24296-family SMBus charger driver with charger and deprecated battery power-supplies, optional regulator-backed OTG VBUS export, extcon USB state reporting, PM-runtime support, IRQ-driven fault/status updates, and optional sysfs register-field introspection.
- Important symbols/config: huge register-field macro set; lookup tables map encoded register values to real currents/voltages; `struct bq24190_dev_info` stores cached fault/status regs, configured limits, extcon/regulator state, PM/IRQ state, and chip-specific ops via `struct bq24190_chip_info`. Firmware/config comes from generic device properties like `disable-reset`, `omit-battery-class`, `ti,system-minimum-microvolt`, plus `power_supply_get_battery_info()` for precharge/termination/current/voltage maxima.
- Dependencies: SMBus byte-data access, power-supply core, runtime PM/autosuspend, delayed work, threaded IRQ, extcon, optional regulator framework, optional sysfs field table, OF match + `i2c_get_match_data()`.
- Integration role: registers charger power-supply as the primary API, optionally a compatibility battery class, syncs input-current-limit from the parent supplier on `external_power_changed`, uses IRQ/runtime-resume paths to refresh cached `SS`/`F` registers, and can export OTG VBUS as a fixed 5V regulator.
- Risks: the deprecated battery-class path still duplicates status/health logic and emits warnings on each access; chip variants differ in `POC`, `F`, and `VPRS` field layout, so the indirection table is correctness-critical; OTG enable defers charge-type restoration through cached `charge_type`; latched FAULT semantics mean correctness depends on IRQ/status refresh rather than raw reads alone.
- Study notes: the architectural center is `bq24190_chip_info_tbl[]` plus `bq24190_check_status()`. Read those before the property handlers. Variant support is mostly encoded as field-layout differences and operation pointers rather than separate drivers.
