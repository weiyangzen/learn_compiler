# Research: sources/bpf-next/drivers/iio/common/hid-sensors/hid-sensor-attributes.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/hid-sensors/hid-sensor-attributes.c`
Large helper library for HID sensor IIO drivers covering unit conversion, VTF encoding/decoding, polling/report-interval handling, hysteresis attributes, timestamp scaling, report latency support, and discovery of common HID feature fields. Important symbols are `unit_conversion[]`, `convert_from_vtf_format()`, `convert_to_vtf_format()`, `hid_sensor_format_scale()`, `hid_sensor_parse_common_attributes()`, and the many exported `hid_sensor_*` helpers. Dependencies are HID sensor-hub APIs and IIO value formatting conventions; consumer drivers reuse this instead of duplicating HID parsing. Risks/study notes: unit/exponent handling is subtle and central to ABI correctness; several helpers interpret negative returned feature values as invalid, which is a policy choice rather than transport failure.
