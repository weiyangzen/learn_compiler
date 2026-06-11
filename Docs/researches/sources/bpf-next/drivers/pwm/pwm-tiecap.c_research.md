# Research: sources/bpf-next/drivers/pwm/pwm-tiecap.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-tiecap.c`
- Purpose: TI eCAP APWM driver for a single channel, backed by the eCAP capture block’s APWM mode.
- Key pieces: `CAP1/CAP2` are active period/duty registers, `CAP3/CAP4` are shadow registers used while running; `ECCTL2` controls APWM mode, polarity, sync disable, and free-running counter start.
- Behavior/integration: `config()` converts nanoseconds to cycles, writes active or shadow registers depending on whether PWM is already enabled, and disables APWM mode when preparing a disabled state; `apply()` handles polarity transitions by disabling first and limits period to 1 second.
- Risks/study notes: disable makes the pin an input per file header, so board wiring matters; suspend/resume explicitly save and restore register state because runtime PM may power the block down.
