# Research: sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_aux.h

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_aux.h`
Minimal header exporting aux-bus helpers to the magnetometer code. It depends only on `inv_mpu_iio.h`, so its integration role is to keep low-level auxiliary bus operations separate from magnetometer policy.
