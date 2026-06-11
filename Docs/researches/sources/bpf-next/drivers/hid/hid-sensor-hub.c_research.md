# Research: sources/bpf-next/drivers/hid/hid-sensor-hub.c

Source group: `group-001866-4202dba8d694`
Grouped report: `Docs/researches/groups/group-001866-4202dba8d694_research.md`

## `sources/bpf-next/drivers/hid/hid-sensor-hub.c`
- Purpose: core HID sensor hub driver that parses hub collections, spawns child MFD devices per physical/application collection, routes raw reports to registered callbacks, and exports feature/input access helpers for sensor clients.
- Key pieces: `struct sensor_hub_data`, callback registry `struct hid_sensor_hub_callbacks_list`, exported APIs `sensor_hub_register_callback/remove_callback`, `sensor_hub_set_feature/get_feature`, `sensor_hub_input_attr_get_raw_value`, `sensor_hub_input_get_attribute_info`, `sensor_hub_device_open/close`, and `sensor_hub_raw_event()`.
- Dependencies/integration: depends on hid-core collection/report model, `mfd_add_hotplug_devices()`, and `linux/hid-sensor-hub.h`; creates child platform devices named `HID-SENSOR-%x` with `hid_sensor_hub_device` platform data.
- Risks/study notes: callback lookup and raw-event dispatch run under spinlocks, so callback implementations must avoid sleeping; suspend/resume callback walks do the same. `sensor_hub_raw_event()` only emits `send_event` once after the field loop using the last matched callback/collection, and sync reads rely on pending state plus raw-event completion rather than direct report parsing.
