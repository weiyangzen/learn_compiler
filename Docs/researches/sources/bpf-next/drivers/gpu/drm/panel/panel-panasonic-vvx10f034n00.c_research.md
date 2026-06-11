# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-panasonic-vvx10f034n00.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-panasonic-vvx10f034n00.c`
- Purpose: DSI panel driver for Panasonic VVX10F034N00 / Novatek NT1397-based 1920x1200 panel with a required minimum power-off interval.
- Important symbols/config: `earliest_wake` stores a real-time timestamp enforcing `MIN_POFF_MS` (500 ms) between unprepare and the next prepare.
- Dependencies/integration: Uses one `power` regulator, DSI peripheral on/off helpers, DT backlight lookup, and a static WUXGA mode.
- Risks: Timing is stateful across power cycles; misuse of system time or out-of-band power control would break the guarantee. There is no reset GPIO, so recovery options are limited to power sequencing.
- Study notes: `prepare()` waits out any remaining minimum-off interval, enables power, waits 250 ms, then sends peripheral-on. `unprepare()` disables power and records the earliest legal wake time.
