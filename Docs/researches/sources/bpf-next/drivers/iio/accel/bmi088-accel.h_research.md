# Research: sources/bpf-next/drivers/iio/accel/bmi088-accel.h

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/bmi088-accel.h`
Small shared header for BMI088-family transport drivers. It defines `enum bmi_device_type`, forward-declares the core API, and exports the shared regmap config and PM ops. Integration role: provides the only stable contract between I2C/SPI wrappers and `bmi088-accel-core.c`. Study note: `BOSCH_UNKNOWN` is placed after concrete device types, and core probe rejects `type >= BOSCH_UNKNOWN`.
