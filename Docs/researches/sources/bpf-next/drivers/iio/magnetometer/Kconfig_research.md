# Research: sources/bpf-next/drivers/iio/magnetometer/Kconfig

Source group: `group-001957-693a5d6d5ddf`
Grouped report: `Docs/researches/groups/group-001957-693a5d6d5ddf_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/Kconfig`
- Purpose: build-time menu for IIO magnetometer drivers and transport splits.
- Important symbols/config: per-driver `config` entries, transport dependencies (`I2C`, `SPI`, `I3C_OR_I2C`, `OF`, `GPIOLIB`), and feature selects like `REGMAP_*`, `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`. Integration role: controls which driver objects from the Makefile are compiled and what common subsystems get selected. Risks/study notes: some entries are compatibility/deprecation shims (`AK09911` selects `AK8975`); several drivers are split into core plus bus-specific frontends.
