# Research: sources/bpf-next/drivers/leds/leds-max8997.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-max8997.c`
- Purpose: platform driver for MAX8997 flash/movie LEDs with runtime-selectable mode via sysfs.
- Important symbols/config: current masks/shifts for flash/movie, LED0/LED1 mode masks, `struct max8997_led`, sysfs `mode` attribute.
- Core behavior: `max8997_led_set_mode()` programs `LEN_CNTL` for FLASH, MOVIE, or pin-control modes and adjusts `max_brightness`; `max8997_led_set_current()` writes current fields to flash/movie current registers; brightness callback also controls boost enable.
- Integration role: child platform driver under MAX8997 MFD, with per-instance ID selecting LED0/LED1.
- Dependencies: MAX8997 private APIs (`max8997_update_reg`), platform data for initial mode/brightness.
- Risks/study notes: brightness callback is non-blocking and unguarded, while mode sysfs uses a mutex; sysfs parsing is string-prefix based and silently maps unknown strings to `MAX8997_NONE`.
