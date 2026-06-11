# Research: sources/bpf-next/drivers/thermal/ti-soc-thermal/omap5-thermal-data.c

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/omap5-thermal-data.c`
- Purpose: OMAP5430 three-sensor data backend for MPU/GPU/CORE.
- Important symbols: three `temp_sensor_registers`, three `temp_sensor_data` descriptors, `omap5430_adc_to_temp[]`, and exported `omap5430_data`.
- Dependencies: `ti-thermal.h`, `ti-bandgap.h`, `omap5xxx-bandgap.h`; hooks thermal exposure/removal, reporting, and CPU cooling only for the CPU domain.
- Integration role: enables the generic TI bandgap driver with feature set `TSHUT_CONFIG | FREEZE_BIT | TALERT | COUNTER_DELAY | HISTORY_BUFFER`.
- Risks: one table/comment mismatch stands out: some entries differ slightly from DRA752/OMAP54xx-like tables, so maintaining exact silicon calibration matters. CORE sensor entry omits PCB slope/constant fields, so defaults come from thermal zone properties.
- Study notes: `sensor_count = 3`; this SoC uses history-buffer registers (`ctrl_dtemp_1/_2`) for trend support.
