# Research: sources/bpf-next/drivers/iio/pressure/cros_ec_baro.c

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/cros_ec_baro.c`
Purpose: ChromeOS EC barometer bridge that exposes a barometer behind the EC sensor hub as an IIO device. Important symbols/config: `struct cros_ec_baro_state`, `cros_ec_baro_read()/write()`, one pressure channel plus timestamp, and scale handling via `MOTIONSENSE_CMD_SENSOR_RANGE`. Integration role: most mechanics come from `cros_ec_sensors_core_*`; this file mainly supplies pressure-specific channel metadata and hooks into the shared EC sensor framework. Risks/study notes: behavior is tightly coupled to the CrosEC command ABI and only accepts `MOTIONSENSE_TYPE_BARO`, so most debugging should include the common EC sensor core rather than this file alone.
