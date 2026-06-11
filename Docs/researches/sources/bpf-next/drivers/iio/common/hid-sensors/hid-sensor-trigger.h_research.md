# Research: sources/bpf-next/drivers/iio/common/hid-sensors/hid-sensor-trigger.h

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/hid-sensors/hid-sensor-trigger.h`
Header exposing trigger/power-management helpers for HID sensor drivers. It declares `hid_sensor_setup_trigger()`, `hid_sensor_remove_trigger()`, `hid_sensor_power_state()`, and `hid_sensor_pm_ops`, and pulls in PM headers. Integration role is narrow but necessary across HID sensor drivers. No risky logic beyond ABI consistency.
