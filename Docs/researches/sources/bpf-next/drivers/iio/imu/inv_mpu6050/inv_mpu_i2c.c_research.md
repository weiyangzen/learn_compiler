# Research: sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_i2c.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_i2c.c`
I2C transport and auxiliary-bus exposure for the legacy driver. It resolves chip type from OF/match/id, builds an I2C regmap, calls `inv_mpu_core_probe()`, optionally enables bypass for the aux bus, creates an `i2c_mux_core`, and may spawn an ACPI-described secondary client; the key study point is the interaction between `magn_disabled`, `i2c-gate` firmware nodes, internal magnetometer support, and externally exposed aux-bus devices.
