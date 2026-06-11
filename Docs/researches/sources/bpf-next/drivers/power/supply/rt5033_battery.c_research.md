# Research: sources/bpf-next/drivers/power/supply/rt5033_battery.c

Source group: `group-003109-b1ddf4c7bba8`
Grouped report: `Docs/researches/groups/group-003109-b1ddf4c7bba8_research.md`

## `sources/bpf-next/drivers/power/supply/rt5033_battery.c`
- Purpose: very small RT5033 fuel-gauge driver exposing voltage, OCV, presence, capacity, and status as a battery `power_supply`.
- Important symbols/config: `struct rt5033_battery`; `rt5033_battery_get_watt_prop()` decodes 12-bit voltage-style readings from paired high/low registers; status is proxied from a supplier via `power_supply_get_property_from_supplier()`.
- Dependencies/integration: standalone I2C client with its own regmap, plus a supplier relationship to another power-supply device for charge status.
- Risks: most `regmap_read()` calls ignore return codes, so read failures can silently produce stale/zero values; capacity reads only `RT5033_FUEL_REG_SOC_H`, so the exported capacity resolution is whatever the high byte alone represents.
- Study notes: there is no interrupt handling, caching, or policy logic here. This file is primarily register decoding glue around the RT5033 fuel-gauge block.
