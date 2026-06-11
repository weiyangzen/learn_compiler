# Research: sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_spi.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/inv_mpu_spi.c`
SPI transport driver for the legacy family. It resolves chip type from SPI/OF/ACPI IDs, creates the SPI regmap, disables the on-chip I2C interface via `inv_mpu_i2c_disable()`, and delegates to `inv_mpu_core_probe()`; the file is mostly glue, with the transport-specific detail being how different chip variants disable I2C (`i2c_if` register vs `USER_CTRL` bit).
