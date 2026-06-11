# Research: sources/bpf-next/drivers/platform/x86/asus-laptop.c

Source group: `group-003080-01b4349b2339`
Grouped report: `Docs/researches/groups/group-003080-01b4349b2339_research.md`

## `sources/bpf-next/drivers/platform/x86/asus-laptop.c`
- Purpose: legacy ASUS ACPI laptop driver combining hotkey input, backlight, LEDs, rfkill, wireless sysfs controls, ambient light sensor, GPS, and Pegatron Lucid accelerometer support.
- Important symbols: core state `struct asus_laptop`; ACPI helpers `write_acpi_int*()` and `acpi_check_handle()`; large hotkey map `asus_keymap`; subsystem init/exit blocks for LEDs, backlight, rfkill, input, Pegatron accelerometer; ACPI notify handler `asus_acpi_notify()`.
- Dependencies: raw ACPI method names under `\_SB.ATKD`, sparse-keymap, backlight, LED class, rfkill, platform devices, DMI, and optional Pegatron-specific ACPI interfaces.
- Integration role: this is the older monolithic ASUS laptop support path. It builds a synthetic platform device with sysfs attributes, wires ACPI notifications to input events/backlight updates, and instantiates multiple helper subsystems around the same firmware handle.
- Risks: two visible correctness issues stand out. `asus_rfkill_exit()` never tears down `wimax`, so that rfkill device leaks on error/remove paths. More seriously, GPS rfkill is registered via `asus_rfkill_setup(..., &asus_gps_rfkill_ops)` with `data = rfk`, but `asus_gps_rfkill_set()` casts `data` to `struct asus_laptop *`, so its callback type does not match the registration path.
- Study notes: Pegatron Lucid devices take many special-case branches (`is_pega_lucid`) for rfkill, ALS, and accelerometer handling. The driver also exposes a broad sysfs surface whose visibility is decided dynamically from ACPI method presence.
