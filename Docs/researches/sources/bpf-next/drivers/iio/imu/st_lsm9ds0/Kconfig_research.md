# Research: sources/bpf-next/drivers/iio/imu/st_lsm9ds0/Kconfig

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm9ds0/Kconfig`
Purpose: Kconfig for the older ST LSM9DS0 / LSM303D combined IMU driver. The core depends on `SYSFS`, excludes older LIS3 accel/magn drivers, and selects the shared ST accel/magn libraries; bus frontends then select per-bus ST helper layers and regmap backends. Integration role is as a wrapper around generic ST sensor subsystems rather than a fully custom IIO implementation.
