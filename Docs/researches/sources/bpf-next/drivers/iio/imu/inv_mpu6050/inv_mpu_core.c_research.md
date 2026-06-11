# Research: sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_core.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_core.c`
Large shared core for the MPU6050/6500/ICM206xx line: per-chip register/config tables, power sequencing, raw channel reads/writes, scale handling, FIFO-rate sysfs, wake-on-motion events, channel/scan-mask definitions, probe, and PM. Important symbols include `hw_info[]`, `inv_mpu6050_switch_engine()`, `inv_mpu6050_read_raw()/write_raw()`, WoM helpers, `inv_mpu6050_init_config()`, and `inv_mpu_core_probe()`; it integrates transport, FIFO/trigger, magnetometer, runtime PM, and legacy sysfs ABI, with notable risks around permissive WHOAMI mismatch handling, legacy/deprecated matrix attrs, and the complexity of keeping power/FIFO/WoM state transitions consistent.
