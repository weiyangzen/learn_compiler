# Research: sources/bpf-next/drivers/iio/imu/st_lsm6dsx/Makefile

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/Makefile`
Purpose: build graph for the LSM6DSx driver family. The main module `st_lsm6dsx.o` is composed from `core`, `buffer`, and `shub`, with separate bus frontends for I2C/SPI/I3C. Integration role: common feature logic is centralized and exported via namespace `IIO_LSM6DSX`.
