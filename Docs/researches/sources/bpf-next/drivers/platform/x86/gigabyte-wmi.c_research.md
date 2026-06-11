# Research: sources/bpf-next/drivers/platform/x86/gigabyte-wmi.c

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/gigabyte-wmi.c`
Purpose: simple Gigabyte motherboard WMI hwmon driver that exposes temperature sensors. Important symbols are the WMI GUID, `gigabyte_wmi_perform_query()`, `gigabyte_wmi_temperature()`, the per-channel visibility mask `usable_sensors_mask`, and static hwmon channel metadata for six temp inputs. Dependencies are WMI/ACPI and the hwmon subsystem. Integration role: probe tests each sensor index with a WMI temperature query, records which ones work, and registers a read-only hwmon device if at least one succeeds. Risks/study notes: `usable_sensors_mask` is global rather than per-device; a returned temperature of `0` is treated as absent; values are signed 8-bit Celsius converted to millidegrees, so there is limited range and precision.
