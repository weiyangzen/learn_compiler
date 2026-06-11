# Research: sources/bpf-next/drivers/leds/trigger/ledtrig-backlight.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/trigger/ledtrig-backlight.c`
- Purpose: Trigger that mirrors display blank/unblank state onto LEDs.
- Important symbols/config: exported `ledtrig_backlight_blank(bool)`, `struct bl_trig_notifier`, per-LED `inverted` sysfs attribute.
- Dependencies/integration: maintains a global list of LEDs using this trigger; other code calls `ledtrig_backlight_blank()` to broadcast blanking events.
- Risks/study notes: it stores and restores a cached brightness, so brightness changes made while blanked can be overwritten when unblanking.
