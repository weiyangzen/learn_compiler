# Research: sources/bpf-next/include/linux/iscsi_boot_sysfs.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/iscsi_boot_sysfs.h`
Purpose: sysfs export framework for iSCSI boot metadata such as initiator, Ethernet, target, and ACPI table properties. Important symbols: property enums for each object type, `struct iscsi_boot_kobj`, `struct iscsi_boot_kset`, and creation/destruction helpers for each kobject class plus host/global ksets. Dependencies: kobject/kset infrastructure, attribute groups, list management, and driver-supplied `show`/visibility/release callbacks. Risks/study notes: the interface is callback-heavy and ownership-sensitive; drivers hand opaque `data` into kobjects and must provide consistent visibility and release behavior.
