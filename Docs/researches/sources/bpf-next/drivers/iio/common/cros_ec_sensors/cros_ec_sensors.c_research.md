# Research: sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_sensors.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_sensors.c`
Main 3-axis ChromeOS EC sensor driver for accel/gyro/mag, building per-axis channels and delegating common ODR/range/buffer logic to the core. Key functions are `cros_ec_sensors_read()`, `cros_ec_sensors_write()`, dynamic channel initialization in probe, and the selection between LPC shared-memory reads and host-command reads. Dependencies are `cros_ec_sensors_core`, EC motion-sense commands, IIO buffer interfaces, and per-sensor platform device IDs. Risks/study notes: calibration scale fallback handles older EC firmwares specially; magnetic sensors cannot set range; correctness of `scan_index` alignment with EC axis order is foundational.
