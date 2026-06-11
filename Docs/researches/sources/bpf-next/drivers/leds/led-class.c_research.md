# Research: sources/bpf-next/drivers/leds/led-class.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/led-class.c`
- Purpose: Main LED class registration/lookup layer: creates `/sys/class/leds/*`, handles naming, suspend/resume hooks, lookup tables, and devm registration.
- Important symbols/config: `leds_class`, `brightness`/`max_brightness` sysfs, lookup paths `of_led_get()` and `led_get()`, name collision handling via `led_classdev_next_name()`, and `led_classdev_register_ext()`.
- Integration/risks/study notes: depends on `led-core.c` for runtime ops and `led-triggers.c` when enabled. Study the naming path (`led_compose_name()` from firmware data, then conflict suffixing), the `LED_REJECT_NAME_CONFLICT` behavior, and how `flash_resume` is invoked from generic resume.
