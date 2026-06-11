# Research: sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_sensors_trace.h

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_sensors_trace.h`
Trace event declaration for `cros_ec_motion_host_cmd`, capturing command ID, sensor ID, input data, return code, and response value. Important details are the `TRACE_SYSTEM cros_ec`, the event field mapping, and `TRACE_INCLUDE_PATH/FILE` that make out-of-tree relative inclusion work during trace generation. It depends on EC motion-sense structs and Linux tracepoint infrastructure. Study note: only `sensor_odr` fields are printed generically, so some commands will have less semantically rich tracing.
