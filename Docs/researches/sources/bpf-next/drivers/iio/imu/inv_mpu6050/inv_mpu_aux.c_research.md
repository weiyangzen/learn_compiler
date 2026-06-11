# Research: sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_aux.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_aux.c`
Implements the chip’s auxiliary I2C-master engine used for external sensors, especially the AKM magnetometer. Core symbols are `inv_mpu_i2c_master_xfer()`, `inv_mpu_aux_init()`, and the exported `inv_mpu_aux_{read,write}()` helpers; integration relies on SLV0-only transfers, temporary sample-rate changes, and status/NACK checks, with the main risk being the synchronous sleep-based transfer model and register restoration paths during failures.
