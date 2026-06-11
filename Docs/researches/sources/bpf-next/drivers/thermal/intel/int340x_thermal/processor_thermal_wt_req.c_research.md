# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_wt_req.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_wt_req.c`
Exports a `workload_request` sysfs group so userspace can read supported workload strings and push a requested workload type through the processor thermal mailbox. Core symbols are `workload_types[]`, `workload_type_store()/show()`, and mailbox command constants from `processor_thermal_device.h`; study error handling because mailbox failures return `false` in `ssize_t` paths and `workload_req_created` is a module-global flag rather than per-device state.
