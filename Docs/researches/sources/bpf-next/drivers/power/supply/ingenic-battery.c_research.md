# Research: sources/bpf-next/drivers/power/supply/ingenic-battery.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/ingenic-battery.c`
- Purpose: minimal `power_supply` battery driver for Ingenic JZ47xx SoCs; it reads a single IIO `"battery"` voltage channel and exposes health plus design/current voltage properties.
- Important symbols/config: `struct ingenic_battery` holds the IIO channel and `power_supply_battery_info`; `ingenic_battery_get_property()` maps voltage to `HEALTH`, `VOLTAGE_NOW`, and design min/max; `ingenic_battery_set_scale()` picks the smallest available `IIO_CHAN_INFO_SCALE` that still covers `voltage_max_design_uv`.
- Dependencies/integration: depends on IIO consumer APIs, device firmware battery info (`power_supply_get_battery_info()`), and DT match `"ingenic,jz4740-battery"`; registers one battery supply named `"jz-battery"`.
- Risks/study notes: `POWER_SUPPLY_PROP_HEALTH` compares `val->intval` against limits even if `iio_read_channel_processed_scale()` failed; scale selection only supports `IIO_AVAIL_LIST` + `IIO_VAL_FRACTIONAL_LOG2`; missing/invalid battery-info voltages abort probe.
