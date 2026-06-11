# Research: sources/bpf-next/drivers/thermal/db8500_thermal.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/db8500_thermal.c`
- Purpose: DB8500 thermal integration built around PRCMU hot/cold threshold interrupts, synthesizing an interpolated temperature because no direct temperature read API is available.
- Important symbols: `db8500_thermal_points[]`, `struct db8500_thermal_zone`, `db8500_thermal_update_config()`, low/high IRQ handlers, `db8500_thermal_get_temp()`.
- Dependencies/integration: depends on PRCMU APIs (`prcmu_config_hotmon`, `prcmu_start_temp_sense`, etc.), two named IRQs, and an OF thermal zone sensor.
- Risks/study notes: the reported temperature is intentionally fake/interpolated between threshold points, so consumers must not treat it as an exact measurement; thermal state advances only on IRQ boundary crossings; suspend/resume resets monitoring back to the lowest threshold band.
