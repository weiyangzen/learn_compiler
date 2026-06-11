# Research: sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_spi.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_spi.c`
SPI transport twin of the I2C driver, creating the SPI regmap, applying SPI-specific interface/slew configuration, and delegating discovery to the shared core probe path. The main symbols are `inv_icm42600_spi_bus_setup()`, the SPI/OF ID tables, and `module_spi_driver()`; integration is straightforward, but study the bus setup because it explicitly enables I3C-related bits, changes slew rates, and disables I2C, so transport assumptions live here rather than in core code.
