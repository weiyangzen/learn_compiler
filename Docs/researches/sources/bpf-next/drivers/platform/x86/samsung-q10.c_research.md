# Research: sources/bpf-next/drivers/platform/x86/samsung-q10.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/samsung-q10.c`
- Purpose: minimal backlight driver for Samsung Q10/Q20/Q25 and Dell Latitude X200 systems using EC ACPI methods `_Q63` and `_Q64` to step brightness down/up.
- Important symbols/configuration: `SAMSUNGQ10_BL_MAX_INTENSITY` is 7; `ec_handle` is captured once from `ec_get_handle()`; `samsungq10_bl_set_intensity()` always walks from max-dim to the requested level by issuing repeated ACPI calls.
- Dependencies/integration: DMI whitelist plus optional `force`; registers only a `backlight_device` on a simple platform bundle.
- Risks: brightness setting is inefficient and state-blind because it replays a fixed number of “down” then “up” events rather than reading current hardware state; only systems exposing the expected EC ACPI hooks will work.
- Study notes: this is a small compatibility driver. The core assumption is that `_Q63` decrements and `_Q64` increments backlight level.
