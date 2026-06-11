# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_sensorhub.c

Source group: `group-003071-909df1dff46b`
Grouped report: `Docs/researches/groups/group-003071-909df1dff46b_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_sensorhub.c`
- Purpose: platform driver that discovers motion sensors behind the EC and registers child platform devices for them.
- Important symbols: `cros_ec_sensorhub_register()` loops over sensor indices using `MOTIONSENSE_CMD_INFO`, retries `-EBUSY` up to `CROS_EC_CMD_INFO_RETRIES`, maps EC motion-sense types to child names, and sets `ec->has_kb_wake_angle` when at least two accelerometers exist; `cros_ec_sensorhub_probe()` chooses modern feature-based enumeration vs legacy fixed two-accelerometer mode.
- Dependencies/configuration: depends on motion-sense commands/features, `cros_ec_check_features()`, `cros_ec_get_sensor_count()`, and optional FIFO/ring support from `cros_ec_sensorhub_ring.*`.
- Integration role: bridge from the EC core into per-sensor platform devices like `cros-ec-accel`, `cros-ec-gyro`, or legacy accelerometer children.
- Risks: unknown sensor types are skipped with warning; modern path continues after per-sensor info failures instead of failing the whole probe; legacy mode hardcodes two sensors if the EC exposes LPC presence bits but not motion-sense feature flags.
- Study notes: the probe path makes feature detection central. FIFO support is optional and, when enabled, the sensorhub registers the ring notifier before returning.
