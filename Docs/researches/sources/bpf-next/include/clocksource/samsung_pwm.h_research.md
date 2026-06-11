# Research: sources/bpf-next/include/clocksource/samsung_pwm.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/clocksource/samsung_pwm.h`
Purpose: shared interface between Samsung PWM clocksource code and PWM driver code. Key symbols/config: `SAMSUNG_PWM_NUM`, config-gated shared `samsung_pwm_lock`, `samsung_pwm_variant`, and `samsung_pwm_clocksource_init()`. Dependencies/integration: ties clocksource init to the PWM hardware block, with variant flags describing register/model differences. Risks/study notes: the lock’s visibility depends on `CONFIG_CLKSRC_SAMSUNG_PWM`, matching the comment about static-vs-shared ownership.
