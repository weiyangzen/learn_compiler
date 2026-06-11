# Research: sources/bpf-next/drivers/iio/orientation/Kconfig

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/orientation/Kconfig`
- Purpose/integration: Kconfig menu for HID-backed orientation/inclinometer IIO drivers.
- Key symbols/config: `HID_SENSOR_INCLINOMETER_3D` and `HID_SENSOR_DEVICE_ROTATION` both depend on `HID_SENSOR_HUB` and select common HID/IIO trigger and buffer helpers.
- Risks/study notes: the select list shows these drivers are tightly coupled to the HID sensor hub stack rather than standalone sensor buses.
