# Research: sources/bpf-next/drivers/iio/imu/bmi160/Kconfig

Source group: `group-001947-c741d907f2a7`
Grouped report: `Docs/researches/groups/group-001947-c741d907f2a7_research.md`

## `sources/bpf-next/drivers/iio/imu/bmi160/Kconfig`
Purpose: Kconfig surface for Bosch BMI160 support, split into a hidden core symbol and bus-specific I2C/SPI frontends. Important configuration is `CONFIG_BMI160`, `CONFIG_BMI160_I2C`, and `CONFIG_BMI160_SPI`, each selecting triggered-buffer support and the proper regmap backend. Integration role: drives which objects in the local Makefile build and how the driver is exposed to kernel configuration. Study note: the help text explicitly mentions optional external BMG160 magnetometer support, but the visible core source still marks magnetometer support as TODO.
