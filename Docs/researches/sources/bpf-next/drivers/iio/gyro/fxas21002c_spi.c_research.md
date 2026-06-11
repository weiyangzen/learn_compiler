# Research: sources/bpf-next/drivers/iio/gyro/fxas21002c_spi.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/fxas21002c_spi.c`
Purpose: SPI wrapper for FXAS21002C.
Important symbols/configuration: SPI regmap config, SPI/OF match tables, PM pointer, namespace import `IIO_FXAS21002C`.
Integration role: mirrors the I2C wrapper and passes SPI ID `name` into the core.
Risks/study notes: again thin; core field mappings and PM behavior dominate runtime behavior.
