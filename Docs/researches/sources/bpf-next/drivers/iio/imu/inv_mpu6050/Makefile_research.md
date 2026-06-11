# Research: sources/bpf-next/drivers/iio/imu/inv_mpu6050/Makefile

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/Makefile`
Build rules for the legacy MPU driver family. The common module aggregates core, ring, trigger, aux, and magnetometer support, while transport modules add I2C+ACPI or SPI glue; this split matches the exported namespace `IIO_MPU6050` used across files.
