# Research: sources/bpf-next/drivers/iio/gyro/bmg160_i2c.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/bmg160_i2c.c`
Purpose: I2C transport wrapper for the BMG160 core.
Important symbols/configuration: 8-bit reg/val regmap config, ACPI/I2C/OF match tables, PM hook wired to `bmg160_pm_ops`.
Integration role: resolves transport-specific regmap creation and device naming, then delegates everything to `bmg160_core_probe()`/`remove()`.
Risks/study notes: if no I2C device ID exists it falls back to `iio_get_acpi_device_name()`, so ACPI naming quality affects IIO device naming.
