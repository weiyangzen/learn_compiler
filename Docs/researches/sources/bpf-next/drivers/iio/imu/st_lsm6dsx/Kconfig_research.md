# Research: sources/bpf-next/drivers/iio/imu/st_lsm6dsx/Kconfig

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/Kconfig`
Purpose: Kconfig surface for the large ST LSM6DSx family across I2C/SPI/I3C. `IIO_ST_LSM6DSX` selects buffer infrastructure, while each bus symbol depends on the transport and selects the matching regmap backend. Integration role is broad family coverage under one core plus bus modules. Risk/study note: the supported-device list is long and reflected later by large per-chip tables, so config correctness depends on those IDs remaining synchronized.
