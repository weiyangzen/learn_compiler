# Research: sources/bpf-next/drivers/platform/loongarch/loongson-laptop.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/loongarch/loongson-laptop.c`
- Purpose: ACPI-based generic Loongson laptop/all-in-one driver handling hotkeys, lid switch events, and vendor backlight control.
- Important symbols: `acpi_evalf()` is a local ACPI method wrapper; `hotkey_map()` loads keymap package `KMAP` into `sparse_keymap`; `event_notify()` decodes ACPI event type/scancode pairs; backlight helpers wrap ACPI methods `ECBG`, `ECBS`, `ECLL`, `ECSL`, `\BLSW`; init registers a platform hotkey driver plus a platform backlight device if firmware methods exist.
- Dependencies/config: ACPI notify handling, sparse-keymap/input, ACPI video backlight policy, backlight subsystem.
- Integration role: top-level laptop support driver, using one “subdriver” abstraction for hotkeys and vendor backlight coordination.
- Risks: ACPI method names and package formats are firmware-specific and weakly validated; `backlight_device_register()` return value is ignored; notify setup tolerates missing devices by partially continuing; several globals (`generic_inputdev`, `hotkey_handle`, `bl_powered`) imply single-device assumptions.
- Study notes: the code is organized around generic helpers and one current subdriver; the event model splits event type from scan code using masks/shifts.
