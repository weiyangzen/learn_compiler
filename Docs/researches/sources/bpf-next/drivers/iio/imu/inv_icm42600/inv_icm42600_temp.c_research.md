# Research: sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_temp.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_temp.c`
Provides direct temperature reads and IIO conversion metadata for the 42600 driver. `inv_icm42600_temp_read()` runtime-resumes the device, enables temp via `inv_icm42600_set_temp_conf()`, reads `INV_ICM42600_REG_TEMP_DATA`, and treats `INV_ICM42600_DATA_INVALID` as `-EBUSY`; the exported `inv_icm42600_temp_read_raw()` exposes raw, scale, and offset, so the file’s role is a small reusable helper used by gyro-side channel dispatch.
