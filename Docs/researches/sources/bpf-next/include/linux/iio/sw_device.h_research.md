# Research: sources/bpf-next/include/linux/iio/sw_device.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/sw_device.h`
Purpose: configfs-facing interface for software-backed IIO devices.  
Important symbols: `struct iio_sw_device_type`, `struct iio_sw_device`, `struct iio_sw_device_ops`, registration/unregistration APIs, create/destroy helpers, and `module_iio_sw_device_driver()`.  
Dependencies/integration: integrates IIO devices with configfs for runtime-instantiated software devices; guarded configfs initialization helper no-ops if configfs is disabled.  
Risks/study notes: probe/remove operate on configfs-created instances rather than hardware enumeration, so lifecycle differs from normal bus drivers.
