# Research: sources/bpf-next/include/linux/hwmon.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/hwmon.h`
Purpose: main hwmon framework API and declarative schema for channel capabilities and callbacks. Important symbols: sensor type enums, per-type attribute enums plus `HWMON_*` bitmasks, `struct hwmon_ops`, `hwmon_channel_info`, `hwmon_chip_info`, registration APIs (`hwmon_device_register_with_info()`, devm variant), event notification, locking, and name sanitization helpers. Dependencies/integration: sits on the driver model and is the central contract between sensor drivers and hwmon core/sysfs generation. Risks/study notes: many older registration APIs are explicitly deprecated here; `hwmon_ops.visible` can bypass `is_visible`, so drivers must choose one model carefully; channel config arrays are NULL-terminated and bitmask-driven, which is the key schema to understand before reading hwmon drivers.
