# Research: sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_magn.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_magn.c`
AKM magnetometer support for MPU9150/9250/9255 using the aux I2C master. It probes/reset/configures the external magnetometer, derives per-axis scale factors from fuse ROM (`ASA`), sets up periodic SLV transfers, handles orientation remapping, and exposes raw reads; integration is tightly coupled to `inv_mpu_aux_*()` and the core’s scan/channel tables, with risks around hard-coded AKM protocol assumptions, max-50Hz rate limiting, and string-based orientation negation logic.
