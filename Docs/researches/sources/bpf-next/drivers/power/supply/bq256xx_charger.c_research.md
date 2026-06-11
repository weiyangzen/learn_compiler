# Research: sources/bpf-next/drivers/power/supply/bq256xx_charger.c

Source group: `group-003103-35ed372b273f`
Grouped report: `Docs/researches/groups/group-003103-35ed372b273f_research.md`

## `sources/bpf-next/drivers/power/supply/bq256xx_charger.c`
- Purpose: multi-variant bq25600/bq25601/bq25611d/bq25618/bq25619 charger driver with charger and battery power-supplies, USB/BC1.2 reporting, optional USB PHY notifier integration for OTG-related updates, and per-variant conversion logic via a chip-info vtable.
- Important symbols/config: register/bitfield macros cover input limits, charge limits, status/fault bits, watchdog, TS-ignore, and variant-specific thresholds; `struct bq256xx_chip_info` is the core abstraction layer for get/set conversions and defaults; `struct bq256xx_init_data` stores DT-configured watchdog/input limits and derived maxima. DT properties handled are `ti,watchdog-timeout-ms`, `input-voltage-limit-microvolt`, `input-current-limit-microamp`, and `ti,no-thermistor`.
- Dependencies: regmap, power-supply core, battery-info API, optional USB PHY notifier, IRQ threading, OF/ACPI/I2C match tables.
- Integration role: probe selects variant ops through match data, registers cleanup that resets the charger and unregisters USB notifiers, optionally subscribes to USB PHY events, registers charger+battery supplies, and initializes hardware defaults and battery-info-based limits. IRQs only refresh cached state and notify userspace.
- Risks: `bq256xx_hw_init()` treats `power_supply_get_battery_info()` failure as a trigger to populate `bat_info->...` defaults, but `bat_info` is only meaningful on success; `POWER_SUPPLY_PROP_HEALTH` mistakenly switches on `state.chrg_stat` when decoding charger faults, so charge-fault reporting is likely wrong; USB notifier work only handles `USB_EVENT_NONE` meaningfully and logs other events as errors.
- Study notes: this file is highly table-driven. Start with `bq256xx_chip_info_tbl[]`, then compare the variant-specific `get/set_vbatreg` and `get/set_ichg` pairs; BQ25618/619 and BQ25611D encode upper ranges through mixed lookup-table + linear formulas.
