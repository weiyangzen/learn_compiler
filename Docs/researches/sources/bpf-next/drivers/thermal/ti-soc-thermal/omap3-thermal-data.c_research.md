# Research: sources/bpf-next/drivers/thermal/ti-soc-thermal/omap3-thermal-data.c

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/omap3-thermal-data.c`
- Purpose: describes OMAP34xx and OMAP36xx thermal sensor register layouts and ADC lookup tables.
- Important symbols: `omap34xx_mpu_temp_sensor_registers`, `omap36xx_mpu_temp_sensor_registers`, corresponding `temp_sensor_data`, two 128-entry `adc_to_temp` tables, and exported `omap34xx_data` / `omap36xx_data`.
- Dependencies: `ti-thermal.h` and `ti-bandgap.h`; uses only one sensor per SoC, domain `"cpu"`, with no cooling registration callbacks.
- Integration role: enables generic `ti-bandgap.c` to support older OMAP3 variants using data-only differences.
- Risks: both configs set `TI_BANDGAP_FEATURE_UNRELIABLE`; comments warn about sensor placement/accuracy. Tables saturate at `125000`, so out-of-range readings above the calibrated top collapse.
- Study notes: fixed `min_freq=max_freq=32768` shows no meaningful programmable bandgap clock scaling for these parts.
