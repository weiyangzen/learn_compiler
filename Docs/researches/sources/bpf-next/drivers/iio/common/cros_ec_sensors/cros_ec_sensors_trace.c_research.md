# Research: sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_sensors_trace.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_sensors_trace.c`
Tracepoint definition unit for ChromeOS EC motion-sense commands. Its main job is generating `CREATE_TRACE_POINTS` and a symbolic command-name table `MOTIONSENSE_CMDS` consumed by the header-defined trace event. Dependency is solely the companion trace header. Integration role is observability, not runtime sensor logic.
