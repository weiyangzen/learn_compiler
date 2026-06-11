# Research: sources/bpf-next/drivers/iio/common/cros_ec_sensors/Kconfig

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/Kconfig`
Kconfig entries for ChromeOS EC IIO support: core library, contiguous 3-axis sensors, lid-angle, and activity sensors. Dependencies tie the stack to `CROS_EC_SENSORHUB`, `SYSFS`, and IIO buffer support; `IIO_CROS_EC_SENSORS_CORE` selects `IIO_BUFFER` and `IIO_TRIGGERED_BUFFER`. Integration role is feature partitioning between shared core and three consumer drivers. Study note: help text indicates virtual/event-style sensors coexist with standard sensor channels.
