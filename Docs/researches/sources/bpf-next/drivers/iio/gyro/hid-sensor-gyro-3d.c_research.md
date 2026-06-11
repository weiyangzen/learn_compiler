# Research: sources/bpf-next/drivers/iio/gyro/hid-sensor-gyro-3d.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/hid-sensor-gyro-3d.c`
Purpose: HID Sensor Hub-backed 3-axis gyroscope driver exposing HID usage data as IIO angular-velocity channels.
Important symbols: `gyro_3d_parse_report()` discovers report metadata and adjusts channel `scan_type.realbits`; `gyro_3d_capture_sample()` stores incoming HID samples/timestamp; `gyro_3d_proc_event()` pushes buffered samples once `data_ready` is set; read/write raw paths proxy sampling frequency and hysteresis through HID sensor helpers.
Dependencies/integration: platform driver under HID Sensor Hub, uses shared HID sensor common/trigger support and IIO buffered interface.
Risks/study notes: sample capture casts raw bytes directly to `u32`/`s64`, so it relies on HID helper alignment/endianness conventions; channel bit width is dynamic and derived from report descriptors.
