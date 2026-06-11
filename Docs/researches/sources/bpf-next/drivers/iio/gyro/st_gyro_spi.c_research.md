# Research: sources/bpf-next/drivers/iio/gyro/st_gyro_spi.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/st_gyro_spi.c`
Purpose: SPI wrapper for ST gyroscope variants.
Important symbols/configuration: same pattern as I2C wrapper but uses `spi->modalias`; OF comments note legacy `-gyro` compatible naming for backward compatibility.
Dependencies/integration: uses ST common SPI helper layer and shared gyroscope core.
Risks/study notes: wrapper behavior is name-driven, so modalias/compatible mismatches will prevent settings resolution even if bus transport works.
