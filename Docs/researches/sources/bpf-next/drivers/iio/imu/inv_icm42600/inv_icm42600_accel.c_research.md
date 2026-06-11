# Research: sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_accel.c

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_accel.c`
- Purpose: accelerometer-side IIO device for ICM-426xx, including direct reads, scale/ODR/calibration bias controls, scan-mode setup, FIFO parsing, and wake-on-motion event support.
- Important symbols: `struct inv_icm42600_sensor_state` in private data stores accel scale table, requested power mode, filter, and timestamp helper; `inv_icm42600_accel_channels[]` exposes XYZ, temp, timestamp, and a ROC event channel; `inv_icm42600_accel_update_scan_mode()` and `inv_icm42600_accel_parse_fifo()` integrate accel into the shared FIFO engine.
- Dependencies/integration: depends on shared state/config helpers from `core`, FIFO helpers from `buffer`, temp helpers from `inv_icm42600_temp.h`, and `inv_sensors_timestamp`. Probe is indirect: `inv_icm42600_core_probe()` creates shared state, then calls `inv_icm42600_accel_init()`.
- Risks/study notes: power mode and ODR are tightly coupled; unsupported mode/ODR pairs are rejected or coerced. WoM threshold handling converts between ROC units and an 8-bit threshold derived from current accel frequency, so changing ODR also rewrites the stored event threshold.
