# Research: sources/bpf-next/include/linux/wmi.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/wmi.h`
ACPI WMI driver-core interface for enumerated WMI devices and drivers. Important pieces are `struct wmi_device`, `struct wmi_buffer`, packed UTF-16 `struct wmi_string`, `struct wmi_driver`, and the method/query/set/invoke helpers plus driver registration macros. Integration is with ACPI objects and the Linux driver model; study notes are the deprecated `notify` vs current `notify_new` split, `min_event_size` enforcement, and the fact that string conversion helpers operate on WMI’s UTF16-LE packed layout.
