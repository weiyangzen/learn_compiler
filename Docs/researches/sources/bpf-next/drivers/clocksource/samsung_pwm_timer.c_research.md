# Research: sources/bpf-next/drivers/clocksource/samsung_pwm_timer.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/samsung_pwm_timer.c`
- Purpose: common Samsung PWM-based timer backend choosing one PWM channel for a continuous clocksource/sched_clock and another for periodic/oneshot clockevents.
- Important symbols: `struct samsung_pwm_clocksource pwm`, `samsung_timer_set_prescale()`, `samsung_timer_set_divisor()`, `samsung_time_setup()`, `samsung_set_next_event()`, `samsung_clocksource_init()`, `_samsung_pwm_clocksource_init()`.
- Dependencies/configuration: depends on `clocksource/samsung_pwm.h` variant data, a global exported `samsung_pwm_lock`, OF or non-OF init paths, and a `"timers"` clock. Variant fields control bit width, divisor encoding, tint status register presence, and output-channel masking.
- Integration role: `_samsung_pwm_clocksource_init()` selects two non-output channels from the variant mask, initializes clock resources, registers the clockevent first, then registers the clocksource and sched_clock.
- Risks: heavy global singleton state prevents multiple independent instances; channel selection is greedy using `fls(mask)`, so DT output-mask correctness is critical; event code patches around a possible `cycles == 0` bug from the clockevents core.
- Study notes: source register addressing is special-cased for channel 4. Resume paths reapply prescaler/divisor and interrupt status setup for both source and event roles.
