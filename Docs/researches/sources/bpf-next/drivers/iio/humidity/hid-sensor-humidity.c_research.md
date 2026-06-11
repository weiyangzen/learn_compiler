# Research: sources/bpf-next/drivers/iio/humidity/hid-sensor-humidity.c

Source group: `group-001946-3f8f6bf4d90a`
Grouped report: `Docs/researches/groups/group-001946-3f8f6bf4d90a_research.md`

## `sources/bpf-next/drivers/iio/humidity/hid-sensor-humidity.c`
Purpose: HID Sensor Hub bridge exposing atmospheric humidity as an IIO device. Important symbols: `hid_humidity_state`, dynamic channel bit-width adjustment in `humidity_adjust_channel_bit_mask()`, raw/scale/offset/sampling/hysteresis handlers, and hub callbacks `humidity_capture_sample()` / `humidity_proc_event()`. Dependencies: HID sensor hub APIs, shared trigger helpers from `"hid-sensor-trigger.h"`, IIO buffered scan with timestamp, and runtime report-descriptor parsing. Integration role: probe parses common HID attributes and the humidity field descriptor, clones channel metadata, sets up a trigger, registers callbacks, and forwards incoming HID samples into the IIO buffer. Risks/study notes: sample capture casts raw HID payload directly to `s32`; only one usage (`HID_USAGE_SENSOR_ATMOSPHERIC_HUMIDITY`) is supported; scale precision is delegated to HID helper formatting, so conversions are opaque unless that code is also inspected.
