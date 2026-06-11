# Research: sources/bpf-next/drivers/iio/imu/inv_icm45600/Kconfig

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/Kconfig`
Build-time configuration for the newer ICM-456xx driver family. `INV_ICM45600` is the common core symbol selected by transport drivers, while `INV_ICM45600_{I2C,SPI,I3C}` pull in the relevant `REGMAP_*` backend and advertise supported chips/modules; integration role is purely Kconfig plumbing, with no hidden policy beyond transport gating and shared IIO buffer/timestamp dependencies.
