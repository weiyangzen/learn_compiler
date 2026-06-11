# Research: sources/bpf-next/drivers/platform/x86/dell/dell-wmi-sysman/sysman.c

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dell-wmi-sysman/sysman.c`
Purpose: core Dell sysman module that discovers WMI BIOS attribute objects, builds the `firmware-attributes` sysfs tree, and provides shared encoding/error-mapping helpers. Important symbols are global `wmi_priv`, buffer helpers (`populate_string_buffer()`, `populate_security_buffer()`), `map_wmi_error()`, generic WMI accessors, `init_bios_attributes()`, and lifecycle helpers `release_attributes_data()` / `sysman_init()`. Dependencies include WMI, DMI OEM-string checks, the separate firmware-attributes class, UTF-8 to UTF-16 conversion, and all attribute/interface subfiles. Integration role: this is the orchestrator that registers setter/password WMI drivers first, creates the class device and top-level ksets, then walks each GUID instance to create per-attribute kobjects and subfiles. Risks/study notes: initialization is all-or-nothing after DMI gating; duplicate attribute names are skipped at kset level; teardown carefully removes sysfs files and kobjects under a mutex; firmware buffer construction is ABI-sensitive and central to all writes.
