# Research: sources/bpf-next/drivers/iio/common/hid-sensors/hid-sensor-trigger.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/hid-sensors/hid-sensor-trigger.c`
Shared trigger/buffer/power-management support for HID sensor IIO devices. Key functions are `_hid_sensor_power_state()`, public `hid_sensor_power_state()`, `hid_sensor_setup_trigger()`, `hid_sensor_remove_trigger()`, buffer pre/post enable hooks, report-latency sysfs helpers, and PM callbacks in `hid_sensor_pm_ops`. Dependencies include HID sensor-hub feature set/get operations, runtime PM, kfifo buffers, IIO triggers, and the attribute helper library namespace. Study notes: it intentionally creates a trigger even with kfifo buffering to preserve legacy userspace expectations around `current_trigger`; state is reference-counted to support multiple users.
