# Research: sources/bpf-next/drivers/power/supply/bq2515x_charger.c

Source group: `group-003103-35ed372b273f`
Grouped report: `Docs/researches/groups/group-003103-35ed372b273f_research.md`

## `sources/bpf-next/drivers/power/supply/bq2515x_charger.c`
- Purpose: regmap-based driver for BQ25150/BQ25155 exposing separate mains and battery power-supply devices, with support for setting charge/input/precharge limits and reading ADC-derived battery voltage/current.
- Important symbols/config: large register list plus per-chip reg-default tables; `struct bq2515x_info` selects regmap defaults and default ILIM; `struct bq2515x_device` owns GPIOs for reset/powerdown/AC-detect/CE and runtime init data. Device property parsing only reads `input-current-limit-microamp`; other charging limits are primarily sourced from `power_supply_get_battery_info()`.
- Dependencies: regmap with cache, GPIO descriptors, power-supply core, battery-info API, OF/I2C match tables.
- Integration role: probe builds regmap, acquires GPIOs, registers mains+battery supplies, disables watchdog/reset behavior, applies battery-info-derived limits, and uses GPIO or status registers to track line power. Battery supply exports measurement-style data (`VOLTAGE_NOW`, `CURRENT_NOW`); mains supply exports configurability and status.
- Risks: `bq2515x_wake_up()` comments imply ship-mode wake handling, but the code path first returns on failed `STAT0` read and otherwise always toggles GPIOs after a successful read; `bq2515x_hw_init()` writes default values when `power_supply_get_battery_info()` fails but dereferences `bat_info` only on success-sensitive paths, so that fallback logic deserves close scrutiny; charging-status logic uses boolean-style bit tests on masked status fields and can be hard to reason about.
- Study notes: understand per-register unit conversions before trusting values: VBAT is ADC-scaled via `DIVISOR`/`VBAT_MULTIPLIER`, and charge current depends on battery-voltage region plus `ICHARGE_RANGE`. This driver mixes GPIO control and register control for charge disable.
