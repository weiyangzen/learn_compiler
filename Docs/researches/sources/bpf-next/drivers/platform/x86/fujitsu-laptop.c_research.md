# Research: sources/bpf-next/drivers/platform/x86/fujitsu-laptop.c

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/fujitsu-laptop.c`
Purpose: Fujitsu laptop support driver covering vendor backlight, hotkeys, platform LEDs, dock/lid/radio status, and optional battery charge-threshold control. Important symbols are the ACPI `FUNC` interface wrapper `call_fext_func()`, separate `struct fujitsu_bl` / `struct fujitsu_laptop`, DMI-based keymap overrides, LED handlers, ACPI notify handlers for brightness and hotkeys, and the battery hook for `charge_control_end_threshold`. Dependencies include ACPI, backlight, input/sparse-keymap, LEDs, platform devices, battery hooks, DMI, and ACPI video policy. Integration role: it registers three drivers together: vendor backlight ACPI device, auxiliary platform driver for common sysfs, and hotkey/features ACPI device; the hotkey side also synchronizes backlight power state when both devices exist. Risks/study notes: the `FUNC` interface multiplexes many unrelated vendor features and returns magic integers such as `UNSUPPORTED_CMD`; hotkeys mix ringbuffer-based GIRB events with status-flag “soft keys”; charge control is exposed only if probing `S006` succeeds.
