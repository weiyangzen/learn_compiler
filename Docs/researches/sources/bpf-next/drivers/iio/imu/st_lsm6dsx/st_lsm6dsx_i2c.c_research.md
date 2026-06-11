# Research: sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_i2c.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_i2c.c`
Purpose: I2C frontend for the LSM6DSx core. It resolves `hw_id` from OF/ACPI/I2C ID tables, creates an 8-bit regmap, and calls `st_lsm6dsx_probe()`. Integration role is straightforward transport binding for the broad chip list. Risk/study note: `hw_id` must be present from match data or device ID; otherwise probe hard-fails with `-EINVAL`.
