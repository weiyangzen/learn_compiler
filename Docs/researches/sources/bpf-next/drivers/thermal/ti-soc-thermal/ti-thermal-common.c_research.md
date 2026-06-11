# Research: sources/bpf-next/drivers/thermal/ti-soc-thermal/ti-thermal-common.c

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/ti-thermal-common.c`
- Purpose: bridges TI bandgap sensors into Linux thermal zones and optional CPU cooling.
- Important symbols: `struct ti_thermal_data`; worker `ti_thermal_work`; temperature computation `__ti_thermal_get_temp()` using `ti_thermal_hotspot_temperature()`; trend callback `__ti_thermal_get_trend()`; exported hooks `ti_thermal_expose_sensor()`, `ti_thermal_remove_sensor()`, `ti_thermal_report_sensor_temperature()`, `ti_thermal_register_cpu_cooling()`, `ti_thermal_unregister_cpu_cooling()`.
- Dependencies: thermal core, cpufreq/cpu cooling, workqueues, OF, local `ti-thermal.h`, `ti-bandgap.h`, and shared `thermal_hwmon.h`.
- Integration role: the generic thermal-facing side used by `ti_bandgap_data` callbacks from SoC tables and `ti-bandgap.c`.
- Risks: `ti_thermal_report_sensor_temperature()` blindly schedules work on stored sensor data; if data lifecycle were wrong this would be fragile. CPU cooling assumes CPU0 policy via `cpufreq_cpu_get(0)`. `ti_thermal_remove_sensor()` only unregisters zones if `our_zone` is set, but this file never sets it in the visible code path.
- Study notes: if a `"pcb"` thermal zone exists, readings are converted from sensor temperature to hotspot estimate using per-SoC slope/constant values; otherwise thermal zone slope/offset defaults are used.
