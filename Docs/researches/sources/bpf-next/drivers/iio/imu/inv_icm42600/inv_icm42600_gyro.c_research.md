# Research: sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_gyro.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_gyro.c`
Implements the IIO gyroscope frontend for ICM-42600-class parts: channel layout, buffered scan format, direct raw reads, scale/ODR/calibration-bias controls, FIFO parsing, and device registration. Key symbols are `inv_icm42600_gyro_channels`, scale/ODR tables, `inv_icm42600_gyro_update_scan_mode()`, offset packing in `inv_icm42600_gyro_{read,write}_offset()`, and `inv_icm42600_gyro_parse_fifo()`; it depends on core config helpers, temp support, buffer helpers, `regmap`, runtime PM, and `inv_sensors_timestamp`, and a visible risk is `gyro_init()` seeding timestamp period from `st->conf.accel.odr` instead of gyro ODR plus tricky shared-register nibble packing for bias registers.
