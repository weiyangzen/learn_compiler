# Research: sources/bpf-next/drivers/iio/light/hid-sensor-als.c

Source group: `group-001953-9f37a77d94d5`
Grouped report: `Docs/researches/groups/group-001953-9f37a77d94d5_research.md`

## `sources/bpf-next/drivers/iio/light/hid-sensor-als.c`
- Purpose: HID sensor-hub IIO driver for ambient-light-class devices, mapping HID usages into intensity, illuminance, color temperature, and chromaticity channels with buffered capture.
- Important symbols/config: `als_usage_ids[]` defines report parsing order; `als_parse_report()` discovers which usages exist and builds channels dynamically; `als_capture_sample()` copies HID samples into `scan.illum[]`, duplicating `HID_USAGE_SENSOR_LIGHT_ILLUM` into both intensity and illuminance channels.
- Dependencies/integration: HID sensor hub callbacks, `hid_sensor_*` common attribute helpers, trigger setup from `hid-sensor-trigger.h`, dynamic scan masks, and platform IDs `HID-SENSOR-200041` / `HID-SENSOR-LISS-0041`.
- Risks/study notes: scale/offset/sampling/hysteresis are shared through common HID helpers rather than device-specific code; both “intensity” and “light” channels can represent the same HID illuminance field; raw sample capture uses direct casts from `raw_data`, so alignment/packing assumptions come from the HID sensor hub layer.
