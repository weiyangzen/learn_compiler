# Research: sources/bpf-next/drivers/mfd/wm831x-spi.c

Source group: `group-002298-5c39d5f5ee8e`
Grouped report: `Docs/researches/groups/group-002298-5c39d5f5ee8e_research.md`

## `sources/bpf-next/drivers/mfd/wm831x-spi.c`
- Purpose: thin SPI transport/binding layer for WM831x devices.
- Important symbols/config: `wm831x_spi_probe()` mirrors the I2C probe path, but sets `spi->mode = SPI_MODE_0` and uses `devm_regmap_init_spi()`; `wm831x_spi_pm` also hooks `.freeze`; `wm831x_spi_ids[]` provides non-DT matching.
- Dependencies/integration: uses the shared `wm831x_regmap_config`, `wm831x_of_match`, and `wm831x_device_init()` entry points from the core layer.
- Risks: `wm831x_spi_init()` logs registration failure but always returns `0`, which can hide failed driver registration during init; no explicit `spi_setup()` call is visible after mutating `spi->mode`.
- Study notes: like the I2C file, this is transport glue only; variant logic and child setup remain centralized in `wm831x-core.c`.
