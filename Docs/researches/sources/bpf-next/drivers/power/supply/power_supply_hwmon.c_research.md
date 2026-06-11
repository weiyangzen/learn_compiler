# Research: sources/bpf-next/drivers/power/supply/power_supply_hwmon.c

Source group: `group-003108-cc17ff852051`
Grouped report: `Docs/researches/groups/group-003108-cc17ff852051_research.md`

## `sources/bpf-next/drivers/power/supply/power_supply_hwmon.c`
- Purpose: adapter layer that exports selected power-supply properties through the hwmon subsystem with unit conversion and visibility/writeability filtering.
- Important symbols: `struct power_supply_hwmon`, property-mapping helpers like `power_supply_hwmon_to_property()`, `power_supply_hwmon_is_visible()`, and the static `power_supply_hwmon_chip_info`.
- Configuration and dependencies: built behind `CONFIG_POWER_SUPPLY_HWMON`; depends on `power_supply_has_property()` and `power_supply_property_is_writeable()` to expose only valid sensors and writable controls.
- Integration role: `power_supply_add_hwmon_sysfs()` is called from the core during registration and again when extensions change; it registers a devres-managed hwmon device named after the power-supply, with `-` rewritten to `_`.
- Data handling: voltage/current values are converted from micro-units to milli-units for hwmon; temperatures are converted from tenths of Celsius to milli-Celsius; overflow checks are explicit.
- Risks and study notes: only a curated subset of power-supply properties is mirrored, so drivers may expose sysfs properties that never appear in hwmon; write support is intentionally narrower than read support.
