# Research: sources/bpf-next/drivers/iio/imu/bmi323/Kconfig

Source group: `group-001947-c741d907f2a7`
Grouped report: `Docs/researches/groups/group-001947-c741d907f2a7_research.md`

## `sources/bpf-next/drivers/iio/imu/bmi323/Kconfig`
Purpose: Kconfig surface for Bosch BMI323 with separate I2C and SPI frontends. Important configuration is `CONFIG_BMI323`, `CONFIG_BMI323_I2C`, and `CONFIG_BMI323_SPI`, selecting triggered-buffer support and the right regmap backend. Integration role: indicates the BMI323 driver follows the same core-plus-transport pattern as BMI160/BMI270.
