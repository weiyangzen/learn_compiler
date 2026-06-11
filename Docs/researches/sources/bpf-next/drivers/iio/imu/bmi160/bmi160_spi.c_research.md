# Research: sources/bpf-next/drivers/iio/imu/bmi160/bmi160_spi.c

Source group: `group-001947-c741d907f2a7`
Grouped report: `Docs/researches/groups/group-001947-c741d907f2a7_research.md`

## `sources/bpf-next/drivers/iio/imu/bmi160/bmi160_spi.c`
Purpose: thin SPI transport wrapper for BMI120/BMI160. Important symbols are `bmi160_spi_probe()`, SPI/ACPI/OF match tables, and the call into `bmi160_core_probe(..., true)` to enable SPI-specific init behavior. Integration role: mirrors the I2C frontend but uses `devm_regmap_init_spi()`. Risk/study note: the module author string is missing a closing `>` in the visible source; harmless functionally, but it is a noticeable metadata typo.
