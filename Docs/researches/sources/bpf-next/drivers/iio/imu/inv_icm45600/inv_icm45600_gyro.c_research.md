# Research: sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_gyro.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_gyro.c`
Gyroscope counterpart to the accel frontend: IIO channel definitions, direct sensor reads, scale/ODR/bias control, hwfifo controls, registration, and FIFO parsing. Key symbols are the two gyro scale tables, `inv_icm45600_gyro_update_scan_mode()`, `_inv_icm45600_gyro_write_odr()`, offset conversion helpers using 14-bit USER registers, and `inv_icm45600_gyro_parse_fifo()`; integration mirrors accel closely, and study should focus on the same pointer-equality FS handling and calibration-range math.
