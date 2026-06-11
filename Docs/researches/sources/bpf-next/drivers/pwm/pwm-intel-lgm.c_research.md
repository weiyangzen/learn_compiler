# Research: sources/bpf-next/drivers/pwm/pwm-intel-lgm.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-intel-lgm.c`
- Purpose: Intel LGM fan-controller PWM driver for fixed-period, 2-wire fan mode.
- Important symbols/config: fixed `LGM_PWM_PERIOD_2WIRE_NS`; `lgm_pwm_apply()` only scales duty into an 8-bit field and rejects inverted polarity or shorter-than-fixed periods; `lgm_pwm_init()` programs default RPM and 2-wire mode.
- Dependencies/integration: MMIO via `regmap`, one clock, one reset control, platform registration.
- Risks/study notes: behavior is intentionally narrow: no polarity switching, no variable period, disable forces inactive output; driver is best read as a fan-control shim rather than a generic PWM implementation.
