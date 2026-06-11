# Research: sources/bpf-next/drivers/pwm/pwm-crc.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-crc.c`
- Purpose: Intel Crystal Cove PMIC PWM/backlight driver using PMIC regmap registers.
- Important symbols: `crc_pwm_calc_clk_div()` maps requested period to the PMIC’s divisor field; `.apply` sequences `BACKLIGHT_EN`, `PWM0_DUTY_CYCLE`, and `PWM0_CLK_DIV`; `.get_state` reconstructs timing from divisor and 8-bit duty level.
- Dependencies/integration: parent `intel_soc_pmic` regmap, single-channel platform child, core `.apply`/`.get_state`.
- Risks: hard maximum period `PWM_MAX_PERIOD_NS`; only normal polarity; enable semantics are tied to backlight control as well as PWM output-enable.
- Study notes: unlike most MMIO drivers, this one is really programming PMIC policy registers rather than a standalone PWM block.
