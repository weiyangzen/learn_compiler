# Research: sources/bpf-next/drivers/leds/trigger/ledtrig-oneshot.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/trigger/ledtrig-oneshot.c`
- Purpose: Trigger that exposes a sysfs-controlled one-shot pulse.
- Important symbols/config: `struct oneshot_trig_data`, sysfs attrs `delay_on`, `delay_off`, `invert`, `shot`; default delay `100 ms`.
- Dependencies/integration: uses generic LED oneshot blink helpers and optional default LED pattern initialization.
- Risks/study notes: `invert` writes immediately force the LED on/off baseline; default-pattern support only accepts exactly two values.
