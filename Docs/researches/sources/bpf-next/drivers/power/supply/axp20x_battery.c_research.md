# Research: sources/bpf-next/drivers/power/supply/axp20x_battery.c

Source group: `group-003102-7b587416f1f9`
Grouped report: `Docs/researches/groups/group-003102-7b587416f1f9_research.md`

## `sources/bpf-next/drivers/power/supply/axp20x_battery.c`
- Purpose: battery/charger power-supply driver for AXP209/221/717/813, with per-variant register decoding for status, capacity, charge current, voltage limits, and charger enable.
- Important symbols/configuration: `struct axp_data` centralizes charge-current scaling (`ccc_scale`, `ccc_offset`), max-voltage helpers, IIO setup, and DT battery-info application; older chips use `AXP20X_CHRG_CTRL1`, AXP717 uses separate CV/current/fault registers and optional `"x-powers,no-thermistor"` handling.
- Dependencies: regmap, power-supply core, IIO channels (`batt_v`, `batt_chrg_i`, `batt_dischrg_i`), OF match data, and `power_supply_get_battery_info()` for DT/fwnode battery characteristics.
- Integration role: `probe()` allocates the battery context, configures variant-specific IIO channels, registers the battery supply, then optionally applies battery info to hardware limits/current settings.
- Risks/study notes: semantics differ by family, especially AXP717 where `HEALTH` clears latched fault bits on read and `CONSTANT_CHARGE_CURRENT_MAX` maps to the programmed current rather than a purely descriptive ceiling; the final probe step always calls `axp20x_get_constant_charge_current()`, which is notable because AXP717 has its own getter path.
