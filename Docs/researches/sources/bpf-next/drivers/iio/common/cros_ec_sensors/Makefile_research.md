# Research: sources/bpf-next/drivers/iio/common/cros_ec_sensors/Makefile

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/Makefile`
Build rules for ChromeOS EC sensor modules. `cros-ec-sensors-core` is a multi-object module (`cros_ec_sensors_core.o` plus tracepoints), while other drivers are independent objects gated by their configs. Integration is straightforward: consumers link against exported core symbols. Risk is low; changes mostly affect module composition.
