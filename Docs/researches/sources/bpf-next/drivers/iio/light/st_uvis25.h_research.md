# Research: sources/bpf-next/drivers/iio/light/st_uvis25.h

Source group: `group-001955-b0c4758ff2d3`
Grouped report: `Docs/researches/groups/group-001955-b0c4758ff2d3_research.md`

## `sources/bpf-next/drivers/iio/light/st_uvis25.h`
- Purpose: Shared interface/header for the ST UVIS25 UV sensor core and bus wrappers.
- Important symbols/config: defines `ST_UVIS25_DEV_NAME`, `struct st_uvis25_hw` (`regmap`, `trig`, `enabled`, `irq`), exports `st_uvis25_probe()` and `st_uvis25_pm_ops`.
- Dependencies/integration/risks: acts as the ABI between `st_uvis25_core.c` and the I2C/SPI frontends; minimal logic here, but the shared `enabled` flag is important because suspend/resume behavior in the core depends on it.
