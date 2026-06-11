# Research: sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_magn.h

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_magn.h`
Small header for magnetometer helpers plus inline scale reporting. `inv_mpu_magn_get_scale()` returns per-axis micro-Gauss coefficients from cached `magn_raw_to_gauss[]`, making this file the ABI bridge between magnetometer setup code and IIO raw/scale callbacks.
