# Research: sources/bpf-next/drivers/pwm/pwm-ntxec.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-ntxec.c`
- Purpose: PWM output driver for the Netronix embedded controller MFD.
- Important symbols/config: fixed time base `125 ns`; `ntxec_pwm_set_raw_period_and_duty_cycle()` interleaves high/low byte writes to minimize transient inconsistent state; no `get_state()` is implemented because hardware lacks readable state.
- Dependencies/integration: uses parent `ntxec` regmap and reuses parent OF node for the child PWM device.
- Risks/study notes: zero duty is handled by disabling the channel because of a hardware oddity where later nonzero writes misbehave unless `ENABLE` is cycled; enable path also disables an auto-off timer.
