# Research: sources/bpf-next/drivers/pwm/pwm-stmpe.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-stmpe.c`
- Purpose: PWM driver for STMPE24xx GPIO expanders, implemented as a microprogram uploader rather than direct duty/period registers.
- Key pieces: enable/disable use `STMPE24XX_PWMCS`; `stmpe_24xx_pwm_config()` writes short instruction sequences to `PWMICx`; STMPE2401 and STMPE2403 differ significantly, with 2403 supporting `LOAD` and 2401 using ramp instructions.
- Behavior/integration: first use switches the pin to PWM alternate function via `stmpe_set_altfunc()`, config writes a three-word program tailored for off/on/intermediate duty, and re-enables if the PWM was previously running.
- Risks/study notes: this is not a generic time-base PWM; period handling is effectively very constrained and there is a hardcoded `msleep(200)` after programming, so updates are slow and hardware-specific.
