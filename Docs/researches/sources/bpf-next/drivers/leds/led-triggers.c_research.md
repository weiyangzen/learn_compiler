# Research: sources/bpf-next/drivers/leds/led-triggers.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/led-triggers.c`
- Purpose: Trigger core for binding LEDs to named event sources, with sysfs selection, registration APIs, and fan-out to attached LEDs.
- Important symbols/config: global `trigger_list`, per-LED `trigger_lock`, sysfs binary attr handlers `led_trigger_read()`/`write()`, `led_trigger_set()`, and broadcast helpers `led_trigger_event()`, `led_trigger_blink()`, `led_mc_trigger_event()`.
- Integration/risks/study notes: integrates with LED class registration and uses RCU plus rwsems for trigger lists. Important study point is activation/deactivation ordering in `led_trigger_set()` to avoid stale work, broken group registration, or use-after-remove behavior.
