# Research: sources/bpf-next/drivers/clk/clk-pwm.c

Source group: `group-001097-fa3acff996f8`
Grouped report: `Docs/researches/groups/group-001097-fa3acff996f8_research.md`

## `sources/bpf-next/drivers/clk/clk-pwm.c`
- Purpose: wraps a PWM output as a clock source, essentially turning a fixed-period PWM into a fixed-rate 50% duty clock.
- Key symbols/config: `struct clk_pwm`, dual ops tables for atomic vs sleepable PWM backends, `clock-frequency` DT override, and `pwm_set_relative_duty_cycle(..., 1, 2)` for a 50% waveform.
- Dependencies/integration/risks: consumes a PWM via `devm_pwm_get()`, validates the PWM period against the requested frequency, registers a no-parent clock, and exports it with `"pwm-clock"` compatibility; rate changes are not supported after probe, and disable paths ignore PWM API errors.
