# Research: sources/bpf-next/drivers/pwm/pwm-tiehrpwm.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-tiehrpwm.c`
- Purpose: TI eHRPWM driver for two channels sharing one time-base period register and clock divider tree.
- Key pieces: `set_prescale_div()` searches `CLKDIV` and `HSPCLKDIV`; `ehrpwm_pwm_config()` computes shared `period_cycles`, enforces that both channels use the same period, programs `TBPRD`, `CMPA/B`, and action-qualifier polarity rules via `AQCTL[A/B]`.
- Behavior/integration: enable/disable operate through action-qualifier software force plus `tbclk`; `apply()` is wrapped with `guard(pm_runtime_active)` and handles polarity changes by disabling first, then reconfiguring and re-enabling.
- Risks/study notes: shared-period enforcement is the main visible constraint; disabling forces low through AQCSFRC rather than just stopping the counter.
