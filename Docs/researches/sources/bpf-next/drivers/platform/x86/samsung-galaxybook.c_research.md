# Research: sources/bpf-next/drivers/platform/x86/samsung-galaxybook.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/samsung-galaxybook.c`
- Purpose: modern Samsung Galaxy Book ACPI driver covering keyboard backlight, firmware attributes, battery charge threshold, platform profile/performance mode, privacy “block recording”, ACPI notifications, and hotkey interception.
- Important symbols/configuration: `struct sawb` models the binary ACPI request/response buffer; `galaxybook_acpi_method()` is the central transport over `CSFI`/`CSXI`; feature IDs such as `GB_SASB_*`, `GB_GUNM_*`, `GB_GUDS_*` drive subcommands; firmware-attributes sysfs is built dynamically per supported feature.
- Dependencies/integration: integrates with LED class, firmware attributes class, platform profile, battery hook/power-supply extension, ACPI notify handlers, i8042 filtering/workqueues, and input switch reporting for camera lens cover semantics.
- Risks: many features depend on undocumented ACPI protocols and exact response lengths/status bytes; multiple paths rely on correct feature-enable ordering, explicitly documented in probe; hotkey handling mixes ACPI notifications and i8042 scan filtering, increasing cross-subsystem coupling.
- Study notes: treat this as a protocol driver. Start with `galaxybook_acpi_method()`, then each feature block layers its own get/set framing on top of that common SAWB transport.
