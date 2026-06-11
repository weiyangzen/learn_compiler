# Research: sources/bpf-next/drivers/pwm/pwm-iqs620a.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-iqs620a.c`
- Purpose: PWM wrapper over the Azoteq IQS620A MFD block, exposing one fixed-period PWM output on GPIO3/LTX.
- Important symbols/config: fixed `IQS620_PWM_PERIOD_NS = 1 ms`; duty is represented as `duty_scale` in 1/256 ms units; `iqs620_pwm_notifier()` replays state after `IQS62X_EVENT_SYS_RESET`.
- Dependencies/integration: depends on parent `iqs62x_core`, its `regmap`, and notifier chain; uses a mutex because device reset and PWM API calls race on the same state.
- Risks/study notes: hardware cannot generate true 0% duty while enabled, so low duty values are modeled by disabling output; `get_state()` reports that compromise rather than raw register semantics.
