# Research: sources/bpf-next/drivers/iio/imu/fxos8700_core.c

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/fxos8700_core.c`
- Purpose: core IIO driver for the NXP FXOS8700 accel+mag combo, supporting direct reads plus scale/ODR configuration.
- Important symbols: `fxos8700_regmap_config` constrains readable/writeable ranges; `struct fxos8700_data` holds regmap, trigger placeholder, and a 3-sample DMA-aligned buffer; `fxos8700_channels[]` exposes accel and magnetometer axes with shared scale and sample-frequency controls.
- Dependencies/integration: relies on `regmap`, `IIO`, and bus frontends to provide transport. Probe performs chip-ID validation, sensor init, then registers a single IIO device named by bus ID or default `"fxos8700"`.
- Risks/study notes: the file explicitly says buffer/trigger/IRQ support is TODO. There are chip-behavior workarounds: accel range and ODR changes require standby mode even when the datasheet suggests otherwise, and accel data are 14-bit left-justified while magnetometer data are full 16-bit.
