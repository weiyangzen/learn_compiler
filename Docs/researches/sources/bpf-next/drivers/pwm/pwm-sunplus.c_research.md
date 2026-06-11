# Research: sources/bpf-next/drivers/pwm/pwm-sunplus.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-sunplus.c`
- Purpose: Sunplus SP7021 four-channel PWM driver with separate frequency and duty registers and a bypass mode for 100% duty.
- Key pieces: `SP7021_PWM_MODE0/1` control output enable and counter enable independently; `SP7021_PWM_FREQ_SCALER=256` is built into the math; `DUTY_DD_SEL(ch)` tags duty writes with the channel index.
- Behavior/integration: `apply()` only accepts unchanged polarity, disables by clearing both output and counter bits, computes `dd_freq` from period, uses bypass plus max duty value for full-on output, then writes `DUTY`, `MODE1`, and `MODE0`.
- Risks/study notes: comments explicitly note a transient mismatch window because `FREQ` and `DUTY` are separate writes; disabling drives low.
