# Research: sources/bpf-next/drivers/platform/x86/acer-wireless.c

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/x86/acer-wireless.c`
- Purpose: minimal ACPI notify driver for Acer airplane-mode/wireless hotkey device `10251229`.
- Important symbols: ACPI notify code `0x80` is the only recognized event and is emitted as a transient `KEY_RFKILL` press/release on a simple input device.
- Integration role: standalone alternative to the larger `acer-wmi` path; binds by ACPI HID rather than WMI GUID.
- Dependencies: ACPI companion/notify APIs, input subsystem, platform device enumeration.
- Risks: unknown notify values only log; there is no stateful rfkill synchronization, only key-event generation.
- Study notes: this file is intentionally tiny and easy to contrast with `acer-wmi.c`, which manages actual device state and multiple subsystems.
