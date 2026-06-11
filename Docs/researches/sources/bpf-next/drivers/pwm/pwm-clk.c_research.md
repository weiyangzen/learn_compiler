# Research: sources/bpf-next/drivers/pwm/pwm-clk.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-clk.c`
- Purpose: adapter that exposes a duty-cycle-capable clock as a single PWM device.
- Important symbols: `pwm_clk_apply()` translates PWM period into `clk_set_rate()` and duty into `clk_set_duty_cycle()`, tracking `clk_enabled` separately because the clk API lacks state queries.
- Dependencies/integration: purely clock framework based, OF match `clk-pwm`, uses `pwmchip_add()`/`remove()` rather than devm add/remove.
- Risks: no `.get_state`; enabling happens before reprogramming so output can transiently use old settings; disabled-line level and 0%/100% behavior depend entirely on the underlying clock driver.
- Study notes: this is not real PWM hardware support, but a bridge from the PWM consumer API to the clock provider API.
