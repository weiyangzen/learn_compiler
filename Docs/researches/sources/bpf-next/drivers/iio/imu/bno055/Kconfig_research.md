# Research: sources/bpf-next/drivers/iio/imu/bno055/Kconfig

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/bno055/Kconfig`
- Purpose: Kconfig entrypoints for the Bosch BNO055 family.
- Important symbols/config: `BOSCH_BNO055` is the common tristate selecting `IIO_BUFFER` and `IIO_TRIGGERED_BUFFER`; bus frontends are `BOSCH_BNO055_SERIAL` and `BOSCH_BNO055_I2C`, with `REGMAP` or `REGMAP_I2C` selected as needed.
- Dependencies/integration: serial support depends on `SERIAL_DEV_BUS`; I2C support depends on `I2C`. Common functionality is split so transports pull in the shared core.
- Risks/study notes: there is no SPI frontend here; only UART and I2C are selectable in this subset.
