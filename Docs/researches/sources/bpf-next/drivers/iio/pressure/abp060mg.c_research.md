# Research: sources/bpf-next/drivers/iio/pressure/abp060mg.c

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/abp060mg.c`
Purpose: older Honeywell ABP direct-mode I2C driver exposing one pressure channel with variant-specific scale/offset derived from part number. Important symbols/config: `enum abp_variant`, `abp_config[]`, `ABP060MG_MIN_COUNTS/MAX_COUNTS`, `abp060mg_get_measurement()`, and `mreq_len` for controllers lacking `I2C_FUNC_SMBUS_QUICK`. Integration role: pure IIO direct mode, no DT/OF table here, with variant selection driven by the I2C device ID table. Risks/study notes: each read blocks for `40ms`, only the pressure word is used from the 2-word reply, and all unit conversion depends on choosing the correct device-id alias from the large table.
