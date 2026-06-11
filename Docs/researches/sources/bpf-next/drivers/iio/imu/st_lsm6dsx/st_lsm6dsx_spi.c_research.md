# Research: sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_spi.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_spi.c`
Purpose: SPI frontend for the LSM6DSx family. It uses standard SPI regmap with 8-bit registers/values, resolves the chip by SPI ID or OF match, and delegates to `st_lsm6dsx_probe()`. Study note: unlike some other transport shims in this set, there is no custom frame logic here.
