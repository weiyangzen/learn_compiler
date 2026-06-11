# Research: sources/bpf-next/drivers/iio/accel/hid-sensor-accel-3d.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/hid-sensor-accel-3d.c`
HID Sensor Hub based accelerometer/gravity driver that converts HID sensor usages into an IIO device with buffering and configurable metadata. Important symbols are duplicated channel templates for `IIO_ACCEL` and `IIO_GRAVITY`, `accel_3d_parse_report()` which derives per-channel bit widths from the HID report descriptor, `accel_3d_read_raw/write_raw()`, and the callback pair `accel_3d_capture_sample()`/`accel_3d_proc_event()` used by the sensor hub. Dependencies are HID sensor hub helpers, the common HID sensor trigger layer, and platform-device glue. Integration role: binds to HID-SENSOR platform instances, parses common sampling/hysteresis attributes, registers a trigger-backed IIO device, and pushes buffered samples once all fields for a report have arrived. Risks/study notes: raw sample capture does direct `*(u32 *)raw_data`/`*(int64_t *)raw_data` casts, so alignment/endian assumptions are implicit; scan metadata is runtime-adjusted per report descriptor; and power is toggled around synchronous raw reads.
