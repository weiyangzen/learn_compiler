# Research: sources/bpf-next/drivers/thermal/ti-soc-thermal/dra752-thermal-data.c

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/dra752-thermal-data.c`
- Purpose: instantiates DRA752 sensor register descriptors, threshold/frequency descriptors, ADC-to-temperature conversion table, and final `ti_bandgap_data`.
- Important symbols: five `temp_sensor_registers` instances, five `temp_sensor_data` instances, `dra752_adc_to_temp[]`, and exported config object `dra752_data`.
- Dependencies: `ti-thermal.h`, `ti-bandgap.h`, `dra752-bandgap.h`; callbacks include `ti_thermal_expose_sensor`, `ti_thermal_remove_sensor`, and CPU cooling registration for the `cpu` domain.
- Integration role: pure data backend for the generic TI bandgap driver; selects features such as `FREEZE_BIT`, `TALERT`, `COUNTER_DELAY`, `HISTORY_BUFFER`, and `ERRATA_814`.
- Risks: large hand-maintained conversion table is correctness-critical; any offset/mask mismatch breaks temperature reads or interrupts for one domain. Only MPU registers cooling, so other domains expose temperature but no cooling hook here.
- Study notes: `sensor_count = 5`; all domains share the same PCB gradient constants from `ti-thermal.h`.
