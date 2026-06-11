# Research: sources/bpf-next/drivers/pwm/pwm-spear.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-spear.c`
- Purpose: ST SPEAr PWM controller driver for four channels with per-channel register windows and optional master enable on SPEAr13xx.
- Key pieces: `spear_pwm_config()` searches prescaler, period value, and duty value satisfying 16-bit register bounds using the formulas documented in comments; per-channel registers are spaced by `num << 4`.
- Behavior/integration: `apply()` only supports normal polarity, configures while the functional clock is enabled, enables by setting `PWMCR_PWM_ENABLE`, and leaves the clock enabled until explicit disable.
- Risks/study notes: no `get_state()` implementation; configure failure is easy if requested values force `pv/dc` outside 16-bit limits or below minimum 1-tick values.
