# Research: sources/bpf-next/drivers/pwm/pwm-rockchip.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-rockchip.c`
- Purpose: Rockchip PWM driver supporting several register layouts and feature sets through `rockchip_pwm_data`.
- Key pieces: per-SoC tables `pwm_data_v1/v2/vop/v3` define register offsets, prescaler, polarity support, lock support, and enable bit pattern; `rockchip_pwm_config()` converts nanoseconds to 32-bit tick counts and optionally uses `PWM_LOCK_EN` for atomic period/duty updates.
- Behavior/integration: `apply()` enables both APB and functional clocks, reads current state, disables first if polarity changes on hardware without lock support, reconfigures registers, and toggles the enable bits encoded in `enable_conf`.
- Risks/study notes: keep an eye on clock-reference semantics, because probe may leave `pc->clk` enabled if hardware was already running; VOP variant swaps control/counter offsets, so data-table correctness is central.
