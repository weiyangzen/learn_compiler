# Research: sources/bpf-next/drivers/iio/imu/inv_icm42600/Kconfig

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/Kconfig`
- Purpose: Kconfig for InvenSense ICM-426xx common core plus I2C/SPI transports.
- Important symbols/config: `INV_ICM42600` selects `IIO_BUFFER` and `IIO_INV_SENSORS_TIMESTAMP`; bus options `INV_ICM42600_I2C` and `INV_ICM42600_SPI` select common core plus transport-specific regmap backends.
- Dependencies/integration: I2C depends on `I2C`, SPI on `SPI_MASTER`. The module names are explicitly documented as `inv-icm42600-i2c` and `inv-icm42600-spi`.
- Risks/study notes: the timestamp helper dependency is important because buffer timing logic in visible source depends on it heavily.
