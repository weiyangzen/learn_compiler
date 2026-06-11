# Research: sources/bpf-next/drivers/leds/trigger/ledtrig-activity.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/trigger/ledtrig-activity.c`
- Purpose: Software trigger that modulates LED blink rate and duty cycle from instantaneous CPU activity.
- Important symbols/config: `struct activity_data`, `led_activity_function()`, `invert` sysfs attribute, panic/reboot notifiers, trigger name `"activity"`.
- Dependencies/integration: samples `kernel_cpustat`, uses timers and LED software blink state flags from `../leds.h`.
- Risks/study notes: sampling math intentionally scales to fit 32-bit intermediates; sysfs updates and timer state are lightly synchronized, so races are possible but likely tolerable for trigger state.
