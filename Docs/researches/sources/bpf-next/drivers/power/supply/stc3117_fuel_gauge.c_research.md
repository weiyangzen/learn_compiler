# Research: sources/bpf-next/drivers/power/supply/stc3117_fuel_gauge.c

Source group: `group-003110-45086a98747f`
Grouped report: `Docs/researches/groups/group-003110-45086a98747f_research.md`

## `sources/bpf-next/drivers/power/supply/stc3117_fuel_gauge.c`
- STC3117 fuel-gauge I2C driver with a 2-second polling loop, using on-chip RAM plus CRC8 to persist state (`hrsoc`, config words, state machine) across resets and to decide whether to restore SOC or fully reinitialize the gauge.
- Core flow: `stc3117_init()` validates chip ID and RAM image, derives `cc_cnf/vm_cnf` from battery capacity and shunt value, programs OCV/SOC tables and mode, then `stc3117_task()` refreshes measurements, handles BATFAIL/POR/GG_RUN conditions, updates running state, and writes the RAM shadow back with a new CRC.
- Integration/risk notes: requires `shunt-resistor-micro-ohms` and `power_supply_battery_info`; probe registers the battery, initializes CRC8 table, and starts delayed work. Visible issues include many unchecked `regmap_read()/bulk_read()` results, `power_supply_get_battery_info()` without a matching `power_supply_put_battery_info()`, and status sign conventions that need careful validation against hardware current polarity.
