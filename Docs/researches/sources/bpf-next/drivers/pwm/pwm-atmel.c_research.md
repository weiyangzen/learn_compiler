# Research: sources/bpf-next/drivers/pwm/pwm-atmel.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-atmel.c`
- Purpose: main Atmel PWM controller driver covering multiple hardware revisions with either shared or separate duty/period update registers.
- Important symbols: revision data tables (`atmel_sam9rl_pwm_data`, `atmel_sama5_pwm_data`, `mchp_sam9x60_pwm_data`); pending-update tracking via `update_pending`, `atmel_pwm_set_pending()`, `atmel_pwm_wait_nonpending()`; `.apply` uses fast duty-only update when period/polarity stay unchanged.
- Dependencies/integration: MMIO registers, prepared clock, OF match data, devm PWM chip registration; `atmel_pwm_enable_clk_if_on()` preserves clock availability if boot firmware left channels active.
- Risks: file header already notes a software bug where disabled-state polarity changes are not honored; update-latency handling polls ISR bits and can time out; period sizing depends on prescaler and per-revision register width.
- Study notes: the distinction between V1 and V2 register layouts is abstracted cleanly, but update-pending semantics are the real subtlety.
