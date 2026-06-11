# Research: sources/bpf-next/drivers/pwm/pwm-sl28cpld.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-sl28cpld.c`
- Purpose: tiny regmap-based driver for a CPLD PWM with one 8-bit counter and only four prescaler-derived frequencies.
- Key pieces: `SL28CPLD_PWM_PERIOD(prescaler)` and `SL28CPLD_PWM_MAX_DUTY_CYCLE(prescaler)` encode the hardware’s reduced counter width at higher frequencies; conversions intentionally simplify to `NSEC_PER_SEC / 32000 * reg`.
- Behavior/integration: `apply()` picks the largest period not exceeding the request via `order_base_2`, computes `cycle`, works around the prescaler-0 100% limitation by forcing prescaler 1, and orders writes to `CYCLE` vs `CTRL` to reduce invalid transient states.
- Risks/study notes: no polarity support, potential glitches on prescaler changes, and disable semantics depend on the broader CPLD pinmux implementation.
