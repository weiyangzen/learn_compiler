# Research: sources/bpf-next/drivers/platform/x86/samsung-laptop.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/samsung-laptop.c`
- Purpose: legacy Samsung laptop driver for SABI/SwSmi firmware interfaces, providing backlight, rfkill, performance mode, USB charging, lid handling, keyboard backlight LEDs, battery life extender, debugfs command access, and suspend/hibernate quirks.
- Important symbols/configuration: `sabi_configs[]` describes two firmware protocol families; `sabi_command()` is the core BIOS interface; `samsung_laptop` aggregates all platform state; platform sysfs attributes include `performance_level`, `battery_life_extender`, `usb_charge`, and `lid_handling`.
- Dependencies/integration: combines raw BIOS memory scanning at `0xf0000`, backlight, rfkill, LED, power-supply extension, debugfs, DMI quirks, PM notifier callbacks, and ACPI video backlight ownership checks.
- Risks: this is heavily firmware-specific and depends on finding signatures in BIOS-mapped memory; debugfs intentionally exposes arbitrary SABI command execution; multiple global/static entry points (`samsung_platform_device`, module params) reflect older driver architecture; failure paths are long and layered.
- Study notes: the two key abstractions are the SABI transport and the per-firmware command table. Most higher-level features are thin wrappers around `sabi_command()` plus sysfs or subsystem glue.
