# Research: sources/bpf-next/drivers/iio/gyro/bmg160_spi.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/bmg160_spi.c`
Purpose: SPI transport wrapper for the BMG160 core.
Important symbols/configuration: SPI regmap config, SPI/OF match tables, PM hooks via `bmg160_pm_ops`.
Integration role: mirrors the I2C wrapper but always uses SPI device ID `name` for the core.
Risks/study notes: no ACPI path is shown; wrapper is thin, so most behavior and bugs live in the shared core.
