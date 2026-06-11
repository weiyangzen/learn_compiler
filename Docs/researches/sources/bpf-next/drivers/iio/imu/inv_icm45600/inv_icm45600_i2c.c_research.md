# Research: sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_i2c.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_i2c.c`
I2C transport binding for ICM-456xx. It validates SMBus block support, fetches a `struct inv_icm45600_chip_info *` from match data, creates an 8-bit regmap, and calls `inv_icm45600_core_probe(regmap, chip_info, true, NULL)`; integration is intentionally minimal, and unlike the older 42600 transport there is no explicit bus-setup register sequence here.
