# Research: sources/bpf-next/drivers/iio/accel/adxl345_i2c.c

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl345_i2c.c`
- Purpose: I2C wrapper for ADXL345/ADXL375.
- Important symbols/configuration: simple I2C regmap config, per-variant `adxl345_chip_info` objects, I2C/OF/ACPI match tables, and `adxl345_i2c_probe()`.
- Dependencies/integration: creates regmap via `devm_regmap_init_i2c()` and delegates all behavior to `adxl345_core_probe()`.
- Risks/study notes: variant differentiation exists only through `chip_info`; since the core visibly ignores `uscale`, this wrapper currently cannot fully express ADXL375 semantics on its own.
