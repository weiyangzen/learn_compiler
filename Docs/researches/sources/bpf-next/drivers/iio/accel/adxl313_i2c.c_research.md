# Research: sources/bpf-next/drivers/iio/accel/adxl313_i2c.c

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl313_i2c.c`
- Purpose: I2C transport wrapper for ADXL312/313/314.
- Important symbols/configuration: per-variant `regmap_config` table, `adxl313_i2c_id`, OF match table, and `adxl313_i2c_probe()`.
- Dependencies/integration: selects chip metadata through `i2c_get_match_data()`, creates a regmap with the variant’s readable/writable tables, then hands off to `adxl313_core_probe()`.
- Risks/study notes: probe assumes match data is always present; there is no fallback if instantiated without OF/ID table data.
