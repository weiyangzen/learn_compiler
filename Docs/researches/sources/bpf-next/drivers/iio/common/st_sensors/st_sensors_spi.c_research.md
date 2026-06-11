# Research: sources/bpf-next/drivers/iio/common/st_sensors/st_sensors_spi.c

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/common/st_sensors/st_sensors_spi.c`
Purpose: SPI transport helper for ST sensors, including optional 3-wire setup. Important symbols: `st_sensors_is_spi_3_wire()` checks DT `spi-3wire` or platform data; `st_sensors_configure_spi_3_wire()` writes the sensor-specific SIM register if supported; `st_sensors_spi_configure()` initializes regmap and metadata, again honoring `multi_read_bit`. Dependencies: SPI regmap, DT/platform data, and sensor-specific `sim` capability in `sensor_settings`. Integration role: shared transport setup for ST SPI drivers so they can focus on per-chip settings tables. Risks: enabling 3-wire mode is a one-shot device write before regmap init; if the settings table is wrong, the bus could become unusable. Study notes: unlike the I2C helper, this file must reason about bus electrical mode before normal register access begins.
