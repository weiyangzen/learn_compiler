# Research: sources/bpf-next/drivers/pwm/pwm-ep93xx.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-ep93xx.c`
- Purpose: PWM driver for Cirrus Logic EP93xx SoCs, one channel per platform device.
- Important symbols: `ep93xx_pwm_apply()` handles polarity changes only while disabled, enables the clock around register access, computes period/duty counts, and orders TERM_COUNT vs DUTY_CYCLE writes carefully if active.
- Dependencies/integration: MMIO, named clock `pwm_clk`, OF match `cirrus,ep9301-pwm`, standard `.apply`.
- Risks: count fields are effectively 16-bit-limited; enabling/disabling manipulates the clock directly and register access requires clock-on; no `.get_state`, so external reconfiguration would not be observed by the core.
- Study notes: polarity handling is the most delicate part because the clock must be enabled even when the PWM is otherwise off.
