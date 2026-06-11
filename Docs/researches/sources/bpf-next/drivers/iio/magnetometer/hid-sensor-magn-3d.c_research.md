# Research: sources/bpf-next/drivers/iio/magnetometer/hid-sensor-magn-3d.c

Source group: `group-001957-693a5d6d5ddf`
Grouped report: `Docs/researches/groups/group-001957-693a5d6d5ddf_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/hid-sensor-magn-3d.c`
- Purpose: HID Sensor Hub-backed IIO magnetometer/rotation driver that maps HID usages into dynamic IIO channels and streaming buffers.
- Important symbols/config: `magn_3d_state`, report-address tables, dynamic channel creation in `magn_3d_parse_report()`, raw reads via `sensor_hub_input_attr_get_raw_value()`, trigger/callback flow through `magn_3d_capture_sample()` and `magn_3d_proc_event()`. Dependencies/integration: HID sensor hub common helpers, IIO buffer/trigger, platform device IDs for HID usage `200083`. Risks/study notes: channel presence and bit widths depend entirely on HID report descriptors; `u32` storage is assumed as the maximum sample width.
