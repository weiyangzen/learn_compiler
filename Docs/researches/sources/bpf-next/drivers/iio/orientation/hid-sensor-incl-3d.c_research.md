# Research: sources/bpf-next/drivers/iio/orientation/hid-sensor-incl-3d.c

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/orientation/hid-sensor-incl-3d.c`
- Purpose/integration: HID sensor-hub IIO driver for a 3-axis inclinometer, exposing X/Y/Z tilt channels with raw data, scale/offset, sampling frequency, hysteresis, and buffered capture through the HID trigger helper.
- Key symbols/config: `incl_3d_state` combines HID callback state, common HID sensor attributes, per-axis attribute descriptors, and buffered scan storage. `incl_3d_parse_report()` discovers report IDs/sizes for the three tilt usages and adjusts channel realbits dynamically; `incl_3d_capture_sample()` and `incl_3d_proc_event()` collect HID samples and push them into IIO buffers.
- Risks/study notes: raw sample extraction uses direct casts from `raw_data` to `u32`/`s64`, so it relies on the HID hub delivering aligned/native-endian payloads as expected by this stack. Because channel bit widths are report-derived, descriptor mismatches can surface as ABI-sized data issues rather than probe failures.
