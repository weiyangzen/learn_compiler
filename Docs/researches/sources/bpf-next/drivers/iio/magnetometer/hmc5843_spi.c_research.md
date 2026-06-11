# Research: sources/bpf-next/drivers/iio/magnetometer/hmc5843_spi.c

Source group: `group-001957-693a5d6d5ddf`
Grouped report: `Docs/researches/groups/group-001957-693a5d6d5ddf_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/hmc5843_spi.c`
- Purpose: SPI frontend for HMC5983 using the same common core.
- Important symbols/config: SPI regmap tables, `read_flag_mask = 0xc0` for autoincrement reads, explicit `SPI_MODE_3` and `8MHz` setup, single supported SPI ID `hmc5983`. Dependencies/integration: shared core and PM ops. Risks/study notes: SPI path is intentionally limited to HMC5983, unlike the broader I2C variant set.
