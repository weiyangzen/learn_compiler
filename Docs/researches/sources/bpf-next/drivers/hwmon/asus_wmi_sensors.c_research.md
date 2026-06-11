# Research: sources/bpf-next/drivers/hwmon/asus_wmi_sensors.c

Source group: `group-001881-f6a301f7312c`
Grouped report: `Docs/researches/groups/group-001881-f6a301f7312c_research.md`

## `sources/bpf-next/drivers/hwmon/asus_wmi_sensors.c`
- Purpose: WMI-based ASUS motherboard hwmon driver for specific Ryzen-era boards; it discovers sensors over the ASUS monitoring GUID and exports them via hwmon.
- Important symbols/config: WMI method IDs (`GET_VERSION/GET_NUMBER/GET_INFO/UPDATE_BUFFER/GET_VALUE`), `asus_wmi_sensor_info` metadata, `asus_wmi_wmi_info` channel arrays grouped by `hwmon_*` type, and `asus_wmi_configure_sensor_setup()` which does a first pass for counts and a second pass to allocate/populate channels.
- Integration/risk/study notes: depends on DMI allowlisting plus WMI/ACPI method behavior; caching is per-source (`SIO` vs `EC`) and guarded by `sensor_data->lock`. Risks are unsupported firmware layouts silently skipped, static `source_last_updated[3]` assuming small source IDs, and repeated WMI round-trips for full-source refreshes.
