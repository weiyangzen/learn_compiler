# Research: sources/bpf-next/drivers/iio/pressure/ms5611_core.c

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/ms5611_core.c`
- Purpose: Shared core for MS5611/MS5607 sensors with PROM CRC validation, oversampling selection, compensation formulas, triggered buffering, and IIO registration.
- Key symbols: `ms5611_prom_is_valid()`, `ms5611_read_prom()`, `ms5611_temp_and_pressure_compensate()`, `ms5607_temp_and_pressure_compensate()`, `ms5611_read_raw()/write_raw()`, channel definitions, and `ms5611_probe()`.
- Dependencies/integration: needs bus-provided reset/PROM/ADC ops and optional regulator `"vdd"`; exports namespace `IIO_MS5611`.
- Risks/study notes: `ms5611_prom_is_valid()` mutates `prom[7]` by clearing the CRC nibble and does not restore it; harmless for current usage, but worth remembering if raw PROM contents ever matter later.
