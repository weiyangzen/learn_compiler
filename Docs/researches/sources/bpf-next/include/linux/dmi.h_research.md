# Research: sources/bpf-next/include/linux/dmi.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dmi.h`
Public DMI/SMBIOS lookup header exposing device/type enums, table record headers, and query/walk helpers. Important symbols are `enum dmi_device_type`, `enum dmi_entry_type`, `struct dmi_header`, `struct dmi_device`, and APIs like `dmi_get_system_info()`, `dmi_first_match()`, `dmi_walk()`, and memory-device accessors. It depends on list/kobject/module device-table infrastructure; integration role is platform quirk detection and firmware inventory access. Risks/study notes: most functionality is compiled out behind `CONFIG_DMI`, returning harmless defaults; users must tolerate absent data and truncated/firmware-defined strings.
