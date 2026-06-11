# Research: sources/bpf-next/drivers/acpi/ac.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/ac.c`
- Purpose: ACPI AC adapter driver exposing mains state through the power-supply subsystem.
- Important symbols: `struct acpi_ac`, `_PSR` read in `acpi_ac_get_state()`, `get_ac_property()`, notify callback `acpi_ac_notify()`, DMI quirks `thinkpad_e530_quirk()` and `ac_only_quirk()`, and platform driver `acpi_ac_driver`.
- Dependencies/integration: integrates ACPI device notifications with `power_supply_register()`, ACPI netlink/notifier chains, and PM resume handling. Matches `ACPI0003`.
- Risks/study notes: firmware quirks are explicit: one path forces “always online”, another adds a delay before reading state after AC events. The driver is intentionally simple: state is refreshed on demand and on notifications, not continuously cached with elaborate synchronization.
