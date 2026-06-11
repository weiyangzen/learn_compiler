# Research: sources/bpf-next/drivers/platform/chrome/wilco_ec/keyboard_leds.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/keyboard_leds.c`
- Purpose: Wilco-specific keyboard backlight driver using legacy mailbox messages.
- Important symbols: `wilco_keyboard_leds_msg` is the on-wire request/response; `kbbl_exist()`, `kbbl_init()`, and `set_kbbl()` implement feature detection, initial state, and brightness changes; `wilco_keyboard_leds_init()` registers LED `platform::kbd_backlight`.
- Dependencies/config: Wilco mailbox API and LED subsystem.
- Integration role: initialized directly by the core driver, not as a separate platform child.
- Risks: `brightness_get` is intentionally absent, assuming EC never changes state itself; existence detection treats `response.status != 0xFF` as supported; firmware must already support PWM mode or driver forces default brightness.
- Study notes: the module uses `brightness_set_blocking`, matching the mailbox round-trip nature.
