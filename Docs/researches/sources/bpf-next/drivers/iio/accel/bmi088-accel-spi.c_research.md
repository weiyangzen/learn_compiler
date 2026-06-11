# Research: sources/bpf-next/drivers/iio/accel/bmi088-accel-spi.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/bmi088-accel-spi.c`
SPI frontend for BMI088-class chips, with a custom `regmap_bus` because reads require setting bit 7 and sending a dummy byte before the payload. Important symbols are `bmi088_regmap_spi_write`, `bmi088_regmap_spi_read`, `bmi088_regmap_bus`, and the standard probe/remove plus SPI/OF tables. Dependencies are SPI core, generic regmap init with a custom bus, and the shared BMI088 core exports. Integration role: converts the BMI088 SPI wire protocol into the transport-neutral regmap expected by `bmi088_accel_core_probe()`. Study note: this file captures the key transport-specific quirk for BMI088 SPI; the rest of behavior lives in core.
