# Research: sources/bpf-next/drivers/power/supply/test_power.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/power/supply/test_power.c`
- Purpose/integration: synthetic test module that registers three supplies (`test_ac`, `test_battery`, `test_usb`) plus an optional `power_supply_ext`; exposes mutable module parameters to emulate charge, voltage, current, presence, health, and extension behavior.
- Key points/risks: battery descriptor exercises writable `CHARGE_BEHAVIOUR` and `CHARGE_TYPES` bitmasks against `psy->desc` capability fields; `test_power_configure_battery_extension()` dynamically registers extension properties such as manufacture year and temp max. Study the parameter plumbing carefully: several `param_get_*` helpers map through `map_ac_online` instead of the matching map, which looks inconsistent and may return wrong strings.
