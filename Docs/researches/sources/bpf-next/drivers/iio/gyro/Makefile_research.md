# Research: sources/bpf-next/drivers/iio/gyro/Makefile

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/Makefile`
Purpose: build wiring for the gyroscope subtree.
Important symbols/configuration: maps `CONFIG_*` symbols to objects/modules; multi-object compositions include `mpu3050-objs` and conditional buffer objects for `itg3200` and `st_gyro`.
Integration role: reflects Kconfig split between core and transport modules (`bmg160_*`, `fxas21002c_*`, `st_gyro_*`), and ties buffer support to `CONFIG_IIO_BUFFER`.
Risks/study notes: `CONFIG_IIO_SSP_SENSORS_COMMONS` is referenced here but not shown in the local Kconfig subset; ST/MPU composition means symbol changes affect module naming/link layout.
