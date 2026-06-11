# Research: sources/bpf-next/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0_i2c.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0_i2c.c`
Purpose: I2C frontend for the LSM9DS0/LSM303D IMU wrapper. It normalizes the device name with `st_sensors_dev_name_probe()`, allocates the wrapper struct, creates an 8-bit regmap with `read_flag_mask = 0x80`, and calls the shared core probe. Study note: OF and ACPI match data provide only names, not numeric hardware IDs.
