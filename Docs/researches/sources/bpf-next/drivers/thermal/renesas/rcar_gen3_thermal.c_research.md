# Research: sources/bpf-next/drivers/thermal/renesas/rcar_gen3_thermal.c

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/renesas/rcar_gen3_thermal.c`
- Purpose: Renesas R-Car Gen3/Gen4/RZ-G2 thermal sensor driver with fuse-backed or default calibration, linearized conversion, multi-sensor-controller support, and optional trip IRQs.
- Important symbols/configuration: `rcar_thermal_info` match data (`scale`, `adj_*`, fuse tables), `rcar_gen3_thermal_tsc`, coefficient builders `rcar_gen3_thermal_shared_coefs()` / `rcar_gen3_thermal_tsc_coefs()`, temperature conversion functions, fuse/default tables, and per-compatible `of_device_id` match data.
- Dependencies/integration: runtime PM, MMIO resources per TSC, optional IRQs, Linux thermal zones, and hwmon sysfs. DT match data chooses the thermal equation parameters and fuse register layout.
- Risks/study notes: if IRQ request setup fails, probe simply clears `ops.set_trips` and continues, so the device becomes a read-only temperature source without hardware trip programming; `pm_runtime_get_sync()` is called without checking its return value; fallback to hardcoded calibration is explicit and important for bring-up.
