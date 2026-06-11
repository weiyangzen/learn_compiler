# Research: sources/bpf-next/include/linux/iio/common/st_sensors_spi.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/common/st_sensors_spi.h`
- Purpose: SPI transport-specific configuration hook for the ST shared sensor library.
- Important symbols: `st_sensors_spi_configure()`.
- Dependencies/integration: depends on `spi_device` and the common ST sensor framework.
- Risks: same transport-split concern as the I2C header.
- Study notes: direct SPI counterpart of `st_sensors_i2c.h`.
