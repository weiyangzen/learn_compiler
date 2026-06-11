# Research: sources/bpf-next/drivers/thermal/ti-soc-thermal/omap4-thermal-data.c

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/omap4-thermal-data.c`
- Purpose: data definitions for OMAP4430, OMAP4460, and OMAP4470.
- Important symbols: one `temp_sensor_registers` for OMAP4430, one richer register set for OMAP4460 reused by OMAP4470, separate threshold structures, `omap4430_adc_to_temp[]`, `omap4460_adc_to_temp[]`, and exported `omap4430_data` / `omap4460_data` / `omap4470_data`.
- Dependencies: `ti-thermal.h`, `ti-bandgap.h`, `omap4xxx-bandgap.h`; uses thermal callbacks and CPU cooling registration.
- Integration role: binds SoC generation differences into feature flags: 4430 supports mode/power/clock control with continuous-only mode; 4460/4470 add TALERT, TSHUT, counters, and temperature reporting callback.
- Risks: `omap4470_data` reuses the 4460 register/threshold structures and ADC table, changing only PCB gradient constants; correctness depends on that equivalence holding.
- Study notes: 4460/4470 populate `.report_temperature = ti_thermal_report_sensor_temperature`, so their TALERT IRQ path updates thermal zones asynchronously.
