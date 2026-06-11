# Research: sources/bpf-next/drivers/iio/gyro/Kconfig

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/Kconfig`
Purpose: Kconfig menu for IIO digital gyroscope drivers.
Important configuration: one symbol per driver family, with transport/library dependencies and `select` chains for common helpers like `IIO_ADIS_LIB`, `REGMAP_*`, `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, and ST sensor core layers.
Integration role: drives which gyroscope objects/modules are built and whether split transport modules (`*_i2c`, `*_spi`) are compiled.
Risks/study notes: some dependencies use `SPI_MASTER`, others `SPI`; module names documented in help text are part of the user-visible build ABI; ordering comment indicates manual maintenance convention.
