# Research: sources/bpf-next/drivers/thermal/thermal_hwmon.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_hwmon.c`
- Purpose: exposes thermal zones through hwmon sysfs, grouping zones with the same type into shared hwmon devices.
- Important symbols: `thermal_hwmon_device`, `thermal_hwmon_temp`, `thermal_add_hwmon_sysfs()`, `thermal_remove_hwmon_sysfs()`, `devm_thermal_add_hwmon_sysfs()`, `temp_input_show()`, `temp_crit_show()`.
- Dependencies: hwmon core, thermal core, per-zone `get_crit_temp` support, global `thermal_hwmon_list`.
- Integration role: creates `tempN_input` and optionally `tempN_crit` attributes for each thermal zone on a hwmon device named after the zone type with `-` replaced by `_`.
- Risks: grouping by normalized type means unrelated zones with identical type strings share one hwmon device; lookup/removal correctness depends on stable type strings and list integrity.
- Study notes: this is a compatibility/accessibility bridge, not a measurement backend; real values still come from `thermal_zone_get_temp()`.
