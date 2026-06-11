# Research: sources/bpf-next/drivers/leds/trigger/ledtrig-heartbeat.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/trigger/ledtrig-heartbeat.c`
- Purpose: Load-average-based heartbeat pattern trigger.
- Important symbols/config: `struct heartbeat_trig_data`, `led_heartbeat_function()`, `invert` sysfs attribute, panic/reboot notifiers, trigger name `"heartbeat"`.
- Dependencies/integration: uses `avenrun[]` and LED software blink state.
- Risks/study notes: panic behavior forces the LED off instead of continuing a visible panic-specific pattern; as with `activity`, sysfs writes are minimally synchronized with the timer callback.
