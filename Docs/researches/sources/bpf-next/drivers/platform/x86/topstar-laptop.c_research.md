# Research: sources/bpf-next/drivers/platform/x86/topstar-laptop.c

Source group: `group-003092-ca4cf6561089`
Grouped report: `Docs/researches/groups/group-003092-ca4cf6561089_research.md`

## `sources/bpf-next/drivers/platform/x86/topstar-laptop.c`
- Purpose: small ACPI extras driver for Topstar laptops, providing hotkey input handling and an optional WLAN LED software workaround.
- Important symbols/configuration: `struct topstar_laptop` ties together ACPI device, helper platform device, input device, and LED class device; `led_workaround` is enabled through DMI callback for board `U931`/`RVP7`.
- Input integration: `topstar_keymap[]` maps ACPI notify codes to brightness, volume, WLAN, media, mail/web, video mode, and touchpad toggle keys using `sparse_keymap`; `topstar_acpi_notify()` suppresses duplicated `0x83/0x84` events before calling `topstar_input_notify()`.
- LED integration: `topstar_led_set()` queries `GETX(0x83)` and conditionally toggles `FNCX(0x83)` because firmware exposes the WLAN indicator/control as a toggle rather than a set operation; LED is only registered on DMI-matched machines with broken hardware switching.
- Platform integration: the driver first enables ACPI notifications with `FNCX(0x86)` in `topstar_acpi_init()`, allocates a separate platform device named `topstar`, then registers input and optionally LED state against that device.
- Dependencies: ACPI notify handling, sparse-keymap input, LED subsystem, DMI matching, and platform-device plumbing.
- Risks/study notes: LED getter just returns cached `led->brightness`, not firmware state; ACPI `FNCX` semantics are toggle-based and model-specific; duplicate-event suppression uses static booleans shared across devices, which is acceptable only because this driver effectively assumes one laptop instance.
