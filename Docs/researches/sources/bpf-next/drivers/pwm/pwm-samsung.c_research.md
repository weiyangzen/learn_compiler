# Research: sources/bpf-next/drivers/pwm/pwm-samsung.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-samsung.c`
- Purpose: Samsung SoC PWM driver for the timer block shared with the Samsung clocksource driver, with DT-variant-specific divider capabilities and output masks.
- Key pieces: `struct samsung_pwm_variant` comes from DT match or platform data and drives counter width, divider base, external-clock mask, and output availability; global `samsung_pwm_lock` serializes shared register access across drivers; `to_tcon_channel()` handles the TCON bit-layout gap after channel 0.
- Behavior/integration: `__pwm_samsung_config()` computes timer input (`tin`) rate and updates `TCNTB/TCMPB`, `set_invert()` maps Linux polarity onto hardware inversion semantics, and resume restores cached per-channel period/duty/inversion/disabled state.
- Risks/study notes: only periods up to 1 second are accepted to avoid 64-bit math; 0% duty is approximated because the hardware cannot emit it directly; shared block synchronization with the clocksource user is a central design point.
