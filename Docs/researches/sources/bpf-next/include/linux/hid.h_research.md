# Research: sources/bpf-next/include/linux/hid.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hid.h`
- Purpose: main internal HID core API and data model: descriptor parsing, reports/fields/usages, device/driver registration, low-level transport hooks, input integration, hidraw/hiddev/debug plumbing, and quirk handling.
- Important symbols: parser item/tag constants; usage-page constants; core structs (`hid_item`, `hid_global`, `hid_local`, `hid_collection`, `hid_usage`, `hid_field`, `hid_report`, `hid_report_enum`, `hid_input`, `hid_battery`, `hid_device`, `hid_parser`, `hid_driver`, `hid_ll_driver`); connect/quirk/group flags; helper APIs for parsing, report submission, raw requests, mapping input usages, power/idle handling, and driver registration.
- Dependencies/integration: pulls in generic kernel infrastructure plus `uapi/linux/hid.h` and `linux/hid_bpf.h`; this header is the nexus tying transports, specialized HID drivers, input, hidraw/hiddev, battery reporting, debugfs, and optional BPF interception together.
- Risks: many contracts are subtle: report sizes are in bits, report IDs may be implicit zero, callbacks run in mixed contexts, and `hid_device_io_start/stop` guard event delivery during probe/remove. ABI-like internal structs are large and heavily shared, so field semantics matter for concurrency and lifetime.
- Study notes: the most useful reading path is `hid_device` -> `hid_report_enum` -> `hid_report` -> `hid_field` -> `hid_usage`, then `hid_driver`/`hid_ll_driver` callbacks to see where transport, parsing, and driver policy split.
