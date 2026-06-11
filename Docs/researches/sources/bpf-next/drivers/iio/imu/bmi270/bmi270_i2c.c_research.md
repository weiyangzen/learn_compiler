# Research: sources/bpf-next/drivers/iio/imu/bmi270/bmi270_i2c.c

Source group: `group-001947-c741d907f2a7`
Grouped report: `Docs/researches/groups/group-001947-c741d907f2a7_research.md`

## `sources/bpf-next/drivers/iio/imu/bmi270/bmi270_i2c.c`
Purpose: I2C frontend for BMI260/BMI270. Important symbols are `bmi270_i2c_probe()`, the match-data based chip selection, and ACPI/OF tables mapping both BMI260 and BMI270 names. Integration role: instantiates a simple 8-bit regmap and calls `bmi270_core_probe()`. Study note: ACPI maps `"BMI0160"` to BMI260 here specifically to catch mislabeled systems, while the core later rejects actual BMI160 silicon by chip ID.
