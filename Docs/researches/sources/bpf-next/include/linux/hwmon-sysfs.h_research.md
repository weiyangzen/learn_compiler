# Research: sources/bpf-next/include/linux/hwmon-sysfs.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/hwmon-sysfs.h`
Purpose: convenience wrapper macros and attribute container types for legacy/custom hwmon sysfs attributes. Important symbols: `struct sensor_device_attribute`, `sensor_device_attribute_2`, conversion helpers, and `SENSOR_ATTR*` / `SENSOR_DEVICE_ATTR*` macro families for RO/RW/WO single- and dual-index attributes. Dependencies/integration: layers on generic device attributes and `container_of`; hwmon drivers use these types when exposing hand-written sysfs files outside the newer `hwmon_chip_info` model. Risks/study notes: macro expansion defines global symbols like `sensor_dev_attr_<name>`, so naming collisions matter; `index`/`nr` are driver-interpreted, not validated by the framework.
