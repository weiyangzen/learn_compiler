# Research: sources/bpf-next/drivers/leds/trigger/ledtrig-default-on.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/trigger/ledtrig-default-on.c`
- Purpose: Trigger that simply turns an LED on when activated.
- Important symbols/config: `defon_trig_activate()`, trigger name `"default-on"`.
- Dependencies/integration: relies only on the generic LED trigger framework.
- Risks/study notes: no deactivate hook, so any state restoration is left to later trigger changes or LED core behavior.
