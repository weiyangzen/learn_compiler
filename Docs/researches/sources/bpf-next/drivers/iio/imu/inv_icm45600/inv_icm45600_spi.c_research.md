# Research: sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_spi.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_spi.c`
SPI transport binding for ICM-456xx. It selects chip info from SPI/OF match data, creates an 8-bit SPI regmap, applies `inv_icm45600_spi_bus_setup()` to tune SPI slew rate, and then calls the common core probe with reset enabled; its main role is transport-specific electrical setup plus module identity.
