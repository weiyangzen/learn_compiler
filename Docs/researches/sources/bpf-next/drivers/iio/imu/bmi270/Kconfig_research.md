# Research: sources/bpf-next/drivers/iio/imu/bmi270/Kconfig

Source group: `group-001947-c741d907f2a7`
Grouped report: `Docs/researches/groups/group-001947-c741d907f2a7_research.md`

## `sources/bpf-next/drivers/iio/imu/bmi270/Kconfig`
Purpose: Kconfig entries for Bosch BMI260/BMI270 support with separate I2C and SPI frontends. Important configuration is `CONFIG_BMI270`, `CONFIG_BMI270_I2C`, and `CONFIG_BMI270_SPI`, each selecting triggered-buffer support plus the appropriate regmap transport. Integration role: enables the object split seen in the Makefile and determines whether firmware-loading capable core code is reachable.
