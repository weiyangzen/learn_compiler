# Research: sources/bpf-next/drivers/media/i2c/ccs-pll.c

Source group: `group-002131-43e722e4cbea`
Grouped report: `Docs/researches/groups/group-002131-43e722e4cbea_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs-pll.c`
- Purpose: generic PLL calculator for MIPI CCS/SMIA/SMIA++ sensors, deriving front-end and back-end clock-tree parameters for VT and OP domains under a rich feature-flag model.
- Important symbols: `ccs_pll_calculate()` is the exported entry point; helpers such as `ccs_pll_calculate_op()`, `ccs_pll_calculate_vt()`, and `ccs_pll_calculate_vt_tree()` search divider/multiplier combinations; `check_fr_bounds()`, `check_bk_bounds()`, and `check_ext_bounds()` enforce sensor constraints; `CCS_PLL_FLAG_*` materially change the equations.
- Dependencies/integration: math-heavy helper shared by CCS-family sensor drivers; depends on `gcd`, `lcm`, V4L2-adjacent sensor configuration data from `ccs-pll.h`, and device debug logging; exported with `EXPORT_SYMBOL_GPL`.
- Risks/study notes: this is effectively ABI-critical clock math, and behavior changes with flags like `DUAL_PLL`, `NO_OP_CLOCKS`, `LANE_SPEED_MODEL`, and FIFO derating/overrating; visible omission: `ccs_pll_limits.min_ext_clk_freq_hz/max_ext_clk_freq_hz` are defined in the header but not explicitly checked here; integer arithmetic is dense and mostly `u32`, so correctness depends on expected sensor-frequency ranges.
