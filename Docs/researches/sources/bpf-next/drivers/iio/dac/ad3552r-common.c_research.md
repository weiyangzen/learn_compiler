# Research: sources/bpf-next/drivers/iio/dac/ad3552r-common.c

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/dac/ad3552r-common.c`
Purpose: shared AD354x/AD355x math, model tables, and firmware-node parsing for both the normal and high-speed drivers. Important symbols: exported `ad3541r_model_data`/`ad3542r_model_data`/`ad3551r_model_data`/`ad3552r_model_data`; `ad3552r_calc_custom_gain()` encodes custom-gain fields; `ad3552r_calc_gain_and_offset()` converts range/custom-gain configuration into IIO scale/offset; property helpers parse reference mode, SDO drive strength, custom gain child nodes, and output-range arrays. Dependencies: `ad3552r.h` register/range definitions, device properties, regulator voltage readback, and exported namespace `IIO_AD3552R`. Integration role: centralizes per-model constants and DT parsing so the SPI and backend/HS drivers stay consistent. Risks: `ad3552r_get_ref_voltage()` enforces an external vref near exactly 2.5 V and returns `-EINVAL` otherwise; `ad3552r_get_custom_gain()` requires a mandatory `custom-output-range-config` child when a standard range is absent. Study notes: the code intentionally computes scale/offset in millivolts plus micro fractions for direct IIO ABI consumption.
