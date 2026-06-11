# Research: sources/bpf-next/drivers/thermal/thermal-generic-adc.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal-generic-adc.c`
- Purpose: generic thermal sensor driver that reads an IIO channel, optionally maps ADC values through a DT lookup table, and registers as a thermal zone plus an IIO temperature provider.
- Important symbols: `gadc_thermal_info`, `gadc_thermal_adc_to_temp()`, `gadc_thermal_get_temp()`, `gadc_iio_register()`, `gadc_thermal_read_linear_lookup_table()`, probe.
- Dependencies: IIO consumer/provider APIs, thermal core, DT property `temperature-lookup-table`, optional hwmon export.
- Integration role: bridges simple ADC-backed sensors into the thermal framework; if no lookup table exists and the channel type is `IIO_TEMP`, it assumes processed values are already milli-Celsius.
- Risks: lookup table interpolation assumes a particular ordering and pair layout with no explicit monotonicity validation; the log message says “DAC” where context is ADC/IIO temperature input.
- Study notes: dual registration is interesting here: one hardware reading service feeds both thermal and IIO user interfaces.
