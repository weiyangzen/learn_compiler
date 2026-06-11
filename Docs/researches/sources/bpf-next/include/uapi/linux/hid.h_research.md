# Research: sources/bpf-next/include/uapi/linux/hid.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/hid.h`
Purpose: Core HID protocol constants shared with userspace.
Important symbols: USB HID class/subclass/protocol values, `enum hid_report_type`, `enum hid_class_request`, descriptor type macros `HID_DT_*`, and `HID_MAX_DESCRIPTOR_SIZE`.
Dependencies/integration: Standalone protocol header used by higher-level HID UAPIs like `hidraw.h` and likely hiddev tooling.
Risks/study notes: Report-type enum values intentionally differ from the wire-spec numbering comment, so code must use named constants rather than assume raw HID spec numbers.
