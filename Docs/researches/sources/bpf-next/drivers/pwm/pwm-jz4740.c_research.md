# Research: sources/bpf-next/drivers/pwm/pwm-jz4740.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-jz4740.c`
- Purpose: Ingenic JZ47xx/X1000 PWM driver built on TCU channels and per-channel clocks.
- Important symbols/config: `jz4740_pwm_can_use_chn()` defaults to channels 2+ unless firmware property overrides; `jz4740_pwm_apply()` rounds clock rate down to fit 16-bit period registers and uses `TCU_TCSR_PWM_INITL_HIGH` tricks to emulate polarity cleanly.
- Dependencies/integration: depends on parent TCU `regmap`, dynamically acquired `timer%u` clocks per requested PWM, and SoC data for channel count.
- Risks/study notes: correctness relies on `clk_round_rate()` rounding down, explicitly called out as an API assumption; disable path writes duty > period to restore init level on TCU2 channels.
