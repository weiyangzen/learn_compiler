# Research: sources/bpf-next/drivers/platform/x86/eeepc-wmi.c

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/eeepc-wmi.c`
Purpose: newer WMI-based Asus Eee PC hotkey driver built on the shared `asus-wmi` framework. Important symbols are the WMI event GUID, sparse keymap, DMI quirk structures, `eeepc_wmi_key_filter()` for the T101MT Home key press/hold/release sequence, and `eeepc_wmi_quirks()` which seeds the shared `asus_wmi_driver`. Dependencies are ACPI for conflict detection with legacy `ASUS010`, DMI quirk matching, and the external `asus-wmi.h` framework. Integration role: this file is thin glue that provides model quirks and key translations, then registers/unregisters through `asus_wmi_register_driver()`. Risks/study notes: it intentionally refuses to load when the legacy ATKD ACPI device is present, because that implies a bad boot ACPI-OSI configuration and would cause overlapping control paths.
