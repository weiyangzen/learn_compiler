# Research: sources/bpf-next/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0_spi.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0_spi.c`
Purpose: SPI frontend for the same wrapper driver. It mirrors the I2C path but uses `devm_regmap_init_spi()` and a SPI-specific `read_flag_mask = 0xc0`, then delegates to `st_lsm9ds0_probe()`. Risk/study note: name resolution again feeds the generic ST accel/magn settings lookup, so modalias correctness matters.
