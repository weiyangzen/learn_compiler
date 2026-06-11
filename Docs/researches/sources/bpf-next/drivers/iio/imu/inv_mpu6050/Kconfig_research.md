# Research: sources/bpf-next/drivers/iio/imu/inv_mpu6050/Kconfig

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_mpu6050/Kconfig`
Kconfig for the legacy MPU6050/6500/ICM206xx family driver. `INV_MPU6050_IIO` is the shared core symbol, while `INV_MPU6050_{I2C,SPI}` select the common code and transport regmap support; note the extra `I2C_MUX` dependency on the I2C variant because this driver can expose the sensor’s auxiliary bus.
