# Research: sources/bpf-next/drivers/iio/accel/Kconfig

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/accel/Kconfig`
- Purpose: accelerometer-specific Kconfig menu, listing a large set of accelerometer drivers and their transport/core split.
- Important symbols/configuration: many drivers use a hidden core symbol plus transport symbols, e.g. `ADXL313` with `ADXL313_I2C`/`ADXL313_SPI`, `ADXL345`, `ADXL355`, `ADXL367`, `ADXL372`, `ADXL380`; common selects include `REGMAP_I2C`, `REGMAP_SPI`, `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, and vendor helper libraries like `IIO_ADIS_LIB`.
- Dependencies/integration: transport-specific configs depend on `I2C`, `SPI`, or `SPI_MASTER`; some entries conflict with legacy/input drivers, e.g. `ADXL345_*` depends on `!INPUT_ADXL34X`; several symbols auto-select shared core features to ensure the runtime stack exists.
- Risks/study notes: Kconfig layering is part of driver architecture here; some drivers are split into reusable cores plus bus shims, others are single-file monoliths. The menu also embeds policy, like default-enabling interface shims for ST drivers.
