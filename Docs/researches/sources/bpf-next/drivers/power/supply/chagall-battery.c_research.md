# Research: sources/bpf-next/drivers/power/supply/chagall-battery.c

Source group: `group-003104-a096db48d8bb`
Grouped report: `Docs/researches/groups/group-003104-a096db48d8bb_research.md`

## `sources/bpf-next/drivers/power/supply/chagall-battery.c`
- Purpose: simple I2C EC battery/LED driver for Pegatron Chagall hardware, exposing one battery power-supply plus two LED class devices.
- Important symbols/config: fixed EC register map for status, voltage, current, capacity, temperature, and charging limits; `chagall_battery_prop_offs[]` maps power-supply properties to 16-bit register offsets; 5-second polling via `CHAGALL_BATTERY_DATA_REFRESH`.
- Dependencies/integration: `regmap_i2c`, power-supply core, LED classdevs, devm delayed work, and OF match `pegatron,chagall-ec`.
- Integration role: probe registers the battery supply, amber/white LEDs with default triggers, then periodically polls battery status and emits `power_supply_changed()` on status transitions.
- Risks/study notes: `PRESENT` is hardcoded to `1`; polling only notifies on status changes, not on gradual voltage/capacity changes; `regmap_bulk_read(..., val, 2)` fills two bytes of a `u32` and relies on local layout rather than explicit `le16` decoding.
