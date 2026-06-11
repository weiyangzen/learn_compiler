# Research: sources/bpf-next/drivers/leds/trigger/ledtrig-panic.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/trigger/ledtrig-panic.c`
- Purpose: Dedicated panic trigger that rebinds `LED_PANIC_INDICATOR` LEDs during kernel panic and hooks `panic_blink`.
- Important symbols/config: global `trigger`, `led_trigger_panic_notifier()`, `led_trigger_set_panic()`.
- Dependencies/integration: reaches into internal LED lists from `../leds.h`; installed from `device_initcall()`.
- Risks/study notes: manipulates trigger lists directly in panic context, assuming that atomic panic semantics make locking unnecessary.
