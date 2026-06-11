# Research: sources/bpf-next/include/linux/platform_data/x86/asus-wmi.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/x86/asus-wmi.h`
Purpose: large shared API/constant header for ASUS WMI functionality. Key symbols: management GUID/UID, many method IDs and device IDs, DSTS masks, `asus_ally_mcu_hack`/`asus_hid_listener`/`asus_hid_event`, and conditional helper prototypes/stubs. Integration role is a central enumeration of ASUS ACPI/WMI device/function identifiers plus cross-driver hooks. Risks/study: the huge magic-number catalog is effectively an internal ABI; disabled-config stubs uniformly return `-ENODEV`.
