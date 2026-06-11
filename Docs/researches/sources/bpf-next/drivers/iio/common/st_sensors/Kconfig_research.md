# Research: sources/bpf-next/drivers/iio/common/st_sensors/Kconfig

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/common/st_sensors/Kconfig`
Purpose: build-time feature switches for the ST common sensor library. Important symbols/configuration: `IIO_ST_SENSORS_I2C` selects `REGMAP_I2C`, `IIO_ST_SENSORS_SPI` selects `REGMAP_SPI`, and `IIO_ST_SENSORS_CORE` enables the shared core. Integration role: lets individual ST sensor drivers depend on a transport shim and/or the core library without duplicating Kconfig selects. Risks: the file is intentionally minimal, so buffer/trigger support is not selected here directly; that wiring happens in the Makefile. Study notes: transport helpers are split from the core, matching the code split in `st_sensors_i2c.c`, `st_sensors_spi.c`, and `st_sensors_core.c`.
