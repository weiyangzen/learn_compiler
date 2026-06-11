# Research: sources/bpf-next/drivers/iio/magnetometer/hmc5843_core.c

Source group: `group-001957-693a5d6d5ddf`
Grouped report: `Docs/researches/groups/group-001957-693a5d6d5ddf_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/hmc5843_core.c`
- Purpose: common regmap/IIO implementation for HMC5843/HMC5883/HMC5883L/HMC5983, including continuous conversion, programmable gain/rate, measurement-configuration enum, and triggered buffering.
- Important symbols/config: variant tables for scales/sample rates/channels, `hmc5843_set_mode()/wait_measurement()/read_measurement()`, ext info enums `meas_conf`, sysfs availability attributes, common probe/remove and PM exports. Dependencies/integration: shared by both bus drivers via namespace `IIO_HMC5843`; uses mount matrix and triggered-buffer setup. Risks/study notes: probe validates only the `"H43"` ID triplet and relies on caller-selected variant ID for channel ordering/scales; no explicit runtime PM.
