# Research: sources/bpf-next/drivers/leds/trigger/ledtrig-input-events.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/trigger/ledtrig-input-events.c`
- Purpose: Global trigger that turns LEDs on for a configurable time after keyboard/mouse/touch input activity.
- Important symbols/config: module param `led_off_delay_ms`, global `input_events_data`, delayed work, trigger name `"input-events"`.
- Dependencies/integration: registers an input handler matching `EV_KEY`, `EV_REL`, or `EV_ABS`; all matching input activity feeds one shared trigger.
- Risks/study notes: state is global, not per-LED or per-input-device; every matching event source prolongs the same timeout.
