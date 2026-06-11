# Research: sources/bpf-next/drivers/hid/hid-sensor-custom.c

Source group: `group-001866-4202dba8d694`
Grouped report: `Docs/researches/groups/group-001866-4202dba8d694_research.md`

## `sources/bpf-next/drivers/hid/hid-sensor-custom.c`
- Purpose: generic/custom HID sensor consumer that exposes sensor fields as dynamic sysfs attributes and streams input samples to userspace via a misc device; also redirects some recognized sensors into specially named platform devices.
- Key pieces: `struct hid_sensor_custom`, `struct hid_sensor_custom_field`, sample header `struct hid_sensor_sample`, enable path via `enable_sensor`, dynamic attribute creation in `hid_sensor_custom_add_attributes()`, misc FIFO path (`hid_sensor_capture_sample`, `hid_sensor_custom_read`), and known-sensor matching/registration helpers.
- Dependencies/integration: sits on top of `hid-sensor-hub` exported APIs, `platform_device`, `miscdevice`, `kfifo`, `sysfs`, and `DMI`; binds platform IDs `HID-SENSOR-2000e1` and `HID-SENSOR-2000e2`, which are created by the sensor-hub core.
- Risks/study notes: only a single misc reader is allowed (`misc_opened` bit), and samples are dropped when FIFO space is insufficient. Dynamic sysfs naming/parsing is string-based and fragile, and `hid_sensor_custom_add_field()` frees `sensor_inst->fields` on `krealloc` failure without clearing the pointer, which is worth checking in cleanup/error paths.
