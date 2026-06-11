# Research: sources/bpf-next/drivers/iio/accel/adxl355_i2c.c

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl355_i2c.c`
- Purpose: I2C transport wrapper for ADXL355/ADXL359.
- Important symbols/configuration: I2C `regmap_config`, match tables, and `adxl355_i2c_probe()`.
- Dependencies/integration: obtains `chip_info` from match data, initializes regmap, and delegates to `adxl355_core_probe()`.
- Risks/study notes: probe hard-fails if match data is absent; there is no fallback based on runtime register probing.
