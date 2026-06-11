# Research: sources/bpf-next/drivers/platform/x86/hp/hp_accel.c

Source group: `group-003084-d40ce43392f5`
Grouped report: `Docs/researches/groups/group-003084-d40ce43392f5_research.md`

## `sources/bpf-next/drivers/platform/x86/hp/hp_accel.c`
- Purpose: HP accelerometer glue driver that binds ACPI-exposed LIS3LV02D hardware to the generic `lis3lv02d` core and an HDD-protection LED.
- Important symbols/config: ACPI IDs `HPQ0004/HPQ6000/HPQ6007`; ACPI methods `ALRD`, `ALWR`, `ALED`; many DMI axis-conversion tables; `hp_accel_i8042_filter()` strips accelerometer scancodes from the keyboard stream.
- Dependencies/integration: depends on `misc/lis3lv02d` core APIs, ACPI companion device, i8042 filter hooks, LED class, platform driver PM callbacks.
- Risks/study notes: correct axis mapping is DMI-dependent and defaults if unknown; the keyboard-bus filter is HPQ6000-specific and stateful on `0xe0` prefixes; driver cleanup must undo both the core init and the i8042 filter.
