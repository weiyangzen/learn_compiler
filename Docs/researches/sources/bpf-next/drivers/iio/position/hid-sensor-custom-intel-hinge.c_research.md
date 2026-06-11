# Research: sources/bpf-next/drivers/iio/position/hid-sensor-custom-intel-hinge.c

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/position/hid-sensor-custom-intel-hinge.c`
- Purpose/integration: HID sensor-hub IIO driver for Intel’s custom hinge sensor, exporting three angular channels labeled hinge/screen/keyboard plus timestamped buffered data.
- Key symbols/config: `hinge_state` tracks three HID field descriptors, common HID attributes, per-channel labels, and scan storage; `hinge_parse_report()` discovers each custom-value field and adjusts channel `realbits`; `hinge_read_label()` exposes stable per-channel labels to userspace.
- Risks/study notes: like the other HID drivers, it depends on descriptor-derived widths and direct casts from HID payloads to `u32`/`int64_t`. The label path is part of the observable ABI, so channel ordering and naming are significant for userspace.
