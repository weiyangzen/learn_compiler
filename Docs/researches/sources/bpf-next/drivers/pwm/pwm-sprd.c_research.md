# Research: sources/bpf-next/drivers/pwm/pwm-sprd.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-sprd.c`
- Purpose: Spreadtrum PWM driver for up to four channels, each requiring two clocks and using fixed `MOD=0xff`.
- Key pieces: channel-local `clk_bulk_data` and cached `clk_rate`; register space is per-channel via `hwid << SPRD_PWM_REGS_SHIFT`; `sprd_pwm_config()` derives `prescale` and `duty` assuming full-range `MOD`.
- Behavior/integration: `get_state()` enables channel clocks first, infers enabled from `SPRD_PWM_ENABLE`, computes period from `PRESCALE` and fixed `MOD_MAX`, and keeps clocks enabled only if the channel is currently active; `apply()` mirrors that lifecycle.
- Risks/study notes: driver intentionally trades flexibility for simple math by fixing MOD; disable stops immediately without finishing the running period.
