# Research: sources/bpf-next/drivers/platform/x86/dell/dell-wmi-ddv.c

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dell-wmi-ddv.c`
Purpose: Dell DDV WMI sensor driver exposing battery metadata/extensions, hwmon fan/temp channels, and debugfs dumps for supported Dell notebooks. Important symbols are the DDV method enum, sensor cache structs, generic WMI query helpers (`dell_wmi_ddv_query_*()`), cache refresh path `dell_wmi_ddv_update_sensors()`, battery index translation via serial numbers, and power-supply extension callbacks. Dependencies are WMI/ACPI, `hwmon`, `power_supply`, `acpi_battery_hook`, `debugfs`, and PM resume hooks. Integration role: on probe it validates interface version `2..3` unless `force=1`, then opportunistically adds battery extensions and hwmon channels depending on kernel config reachability. Risks/study notes: sensor buffers are cached for one second and invalidated on resume; translation from ACPI battery objects to DDV battery slots is heuristic and accepts both decimal and hex serial presentations; package/buffer layout checking is defensive because firmware can return malformed sizes; unsupported subsystems only warn, so partial functionality is expected.
