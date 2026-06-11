# Research: sources/bpf-next/drivers/pwm/pwm-tegra.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-tegra.c`
- Purpose: Tegra PWM controller driver with SoC-specific channel counts and maximum IP clock rates, plus runtime PM and OPP-based clock scaling on single-channel generations.
- Key pieces: register format is simple: enable bit, 8-bit duty, 13-bit scale; `tegra_pwm_soc` describes `num_channels` and `max_frequency`; `tegra_pwm_config()` optionally retunes the source clock via `dev_pm_opp_set_rate()` when each controller instance serves exactly one channel.
- Behavior/integration: `apply()` only supports normal polarity, configures duty/scale, enables by setting `PWM_ENABLE`, and uses runtime PM to keep the clock on only while active; probe locks the controller at max frequency first to derive `min_period_ns`.
- Risks/study notes: multi-channel SoCs cannot retune clocks per channel, so one cached `clk_rate` applies to all; disable is abrupt and does not finish the current period.
