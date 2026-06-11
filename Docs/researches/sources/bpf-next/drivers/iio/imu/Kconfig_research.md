# Research: sources/bpf-next/drivers/iio/imu/Kconfig

Source group: `group-001946-3f8f6bf4d90a`
Grouped report: `Docs/researches/groups/group-001946-3f8f6bf4d90a_research.md`

## `sources/bpf-next/drivers/iio/imu/Kconfig`
Purpose: Kconfig menu for IIO IMU drivers plus the shared ADIS helper library options. Important configuration: per-driver tristates, transport dependencies, nested `source` inclusions for subdirectories, and helper symbols `IIO_ADIS_LIB` / `IIO_ADIS_LIB_BUFFER`. Integration role: build-time entry point for IMU coverage in this tree; it also makes `IIO_ADIS_LIB_BUFFER` select `IIO_TRIGGERED_BUFFER`, which directly affects ADIS drivers in this work item. Risks/study notes: some chip families are split across subdirectories, so this file only shows the top-level dependency graph.
