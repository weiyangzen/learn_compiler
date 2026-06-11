# Research: sources/bpf-next/drivers/pwm/pwm-sifive.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-sifive.c`
- Purpose: SiFive PWM driver for a 4-channel comparator-based PWM block whose hardware semantics are inverted relative to a conventional active-high duty representation.
- Key pieces: `pwm_sifive_update_clock()` chooses `PWMCFG_SCALE` based on a shared `approx_period`, writes `EN_ALWAYS`, and updates `real_period`; `get_state()` and `apply()` invert the comparator value around `2^PWM_SIFIVE_CMPWIDTH - 1`.
- Behavior/integration: all users share one hardware period, tracked by `approx_period` and guarded by `user_count`; a clock-rate notifier recomputes scaling after `POST_RATE_CHANGE`; probe also reconstructs enabled clock refcounts by inspecting hardware state.
- Risks/study notes: shared-period enforcement returns `-EBUSY` for conflicting users; mixed old/new period+duty on reconfiguration is explicitly unavoidable; `0%` duty is impossible in hardware and is saturated to the minimal representable active time.
