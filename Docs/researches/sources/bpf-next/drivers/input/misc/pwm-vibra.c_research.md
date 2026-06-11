# Research: sources/bpf-next/drivers/input/misc/pwm-vibra.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/pwm-vibra.c`
PWM-based vibrator / rumble driver exposing `FF_RUMBLE` through the input memless FF interface. Important fields in `struct pwm_vibrator` are the main PWM, optional direction PWM, optional enable GPIO, regulator `vcc`, and the deferred `play_work`; `pwm_vibrator_play_effect()` maps strong/weak magnitude into a single `level`. It depends on PWM, regulator, GPIO consumer, input FF core, and an optional `direction-duty-cycle-ns` device property. Integration is straightforward for simple haptics, but note that no explicit locking protects `level` across work/suspend/resume, so analysis should treat it as single-writer/event-driven rather than strongly synchronized.
