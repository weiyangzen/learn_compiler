# Research: sources/bpf-next/include/linux/power/twl4030_madc_battery.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/power/twl4030_madc_battery.h`
Platform-data header for a TWL4030 MADC-based “dumb” battery driver. It defines per-voltage calibration points (`twl4030_madc_bat_calibration`) and `twl4030_madc_bat_platform_data` with total capacity plus separate charging/discharging curves. Integration role is board-provided voltage-to-capacity heuristics; risk is that capacity estimation quality depends entirely on these tables, including explicit end markers and size fields.
