# Research: sources/bpf-next/drivers/clocksource/timer-loongson1-pwm.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-loongson1-pwm.c`
Uses a Loongson-1 PWM timer as both clockevent and a synthetic clocksource. Key pieces are the `timer_of`-based event path, `ls1x_clocksource_read()` that combines `jiffies` with the PWM counter, `ls1x_timer_lock`, and `clocksource_register_hz()` with a custom `struct ls1x_clocksource`; it depends on `timer-of.h`, raw spinlocks, and the clocksource core. Integration role: the PWM interrupt drives periodic/oneshot events, while clocksource emulates continuity because the underlying PWM counter alone is too awkward. Risks/study notes: clocksource correctness relies on `jiffies` side effects and static `old_count`/`old_jifs`, only 24-bit native width is available, and the comment explicitly admits previous smarter approaches were buggy.
