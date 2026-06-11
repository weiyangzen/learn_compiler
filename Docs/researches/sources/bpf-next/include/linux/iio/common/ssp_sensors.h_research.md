# Research: sources/bpf-next/include/linux/iio/common/ssp_sensors.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/common/ssp_sensors.h`
- Purpose: common interface for Samsung Sensor Subsystem Platform (SSP) sensors.
- Important symbols: fixed payload sizes, `enum ssp_sensor_type`, `struct ssp_sensor_data`, and control APIs to register consumers and enable/disable/change-delay for SSP sensor streams.
- Dependencies/integration: depends on IIO and an opaque `struct ssp_data`. This is a shared contract between SSP core and per-sensor consumers.
- Risks: payload sizing is sensor-type specific and fixed by macros; `process_data` implementations must match the correct binary layout.
- Study notes: mostly inventory/control plumbing rather than sensor math.
