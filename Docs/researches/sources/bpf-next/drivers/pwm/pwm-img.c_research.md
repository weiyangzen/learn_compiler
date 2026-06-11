# Research: sources/bpf-next/drivers/pwm/pwm-img.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-img.c`
- Purpose: Imagination Technologies PWM block driver with runtime PM and shared syscon interaction for PDM/PWM muxing.
- Important symbols/config: `img_pwm_config()` selects one of four divider modes and computes `timebase`/`duty`; `img_pwm_soc_data.max_timebase` constrains valid periods; only normal polarity is accepted.
- Dependencies/integration: requires MMIO registers, `sys_clk` and `pwm_clk`, a syscon regmap from `img,cr-periph`, runtime autosuspend, and sleep-state save/restore buffers in `struct img_pwm_chip`.
- Risks/study notes: `min_period_ns` is artificially bounded by `MIN_TMBASE_STEPS` for duty resolution; enable path also clears PDM bits in shared peripheral registers; suspend/resume manually snapshots channel/config registers outside regcache.
