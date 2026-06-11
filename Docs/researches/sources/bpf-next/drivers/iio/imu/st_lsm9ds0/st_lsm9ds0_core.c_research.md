# Research: sources/bpf-next/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0_core.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0_core.c`
Purpose: core wrapper that instantiates separate accel and magnetometer IIO devices using the generic ST sensor frameworks. Key functions are `st_lsm9ds0_probe_accel()`, `st_lsm9ds0_probe_magn()`, and exported `st_lsm9ds0_probe()`, which also bulk-enables optional regulators first. Dependencies are `st_accel_get_settings()`, `st_magn_get_settings()`, `st_accel_common_probe()`, and `st_magn_common_probe()` from external ST IIO support code. Risks/study notes: this file does not define channel/register behavior itself, so investigation of runtime semantics must continue into the shared ST sensor libraries.
