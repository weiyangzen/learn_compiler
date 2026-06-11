# Research: sources/bpf-next/drivers/pwm/pwm-omap-dmtimer.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-omap-dmtimer.c`
- Purpose: PWM implementation on top of TI OMAP dual-mode timers.
- Important symbols/config: integrates via `struct omap_dm_timer_ops`; `pwm_omap_dmtimer_config()` computes timer load/match values from requested period/duty; `pwm_omap_dmtimer_set_polarity()` stops and restarts the timer because active polarity changes are unsupported in-place.
- Dependencies/integration: binds to a timer referenced by DT phandle `ti,timers`; optional `ti,prescaler` and `ti,clock-source` configure the underlying timer; uses timer-specific platform data from the timer device.
- Risks/study notes: active reconfiguration can produce mixed old/new periods, called out in the file header; correctness depends on the timer driver’s ops implementation, so this file is mostly glue plus timing arithmetic.
