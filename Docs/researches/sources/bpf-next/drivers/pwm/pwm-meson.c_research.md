# Research: sources/bpf-next/drivers/pwm/pwm-meson.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-meson.c`
- Purpose: Amlogic Meson PWM driver built from mux/divider/gate clocks plus high/low counters for two channels.
- Important symbols/config: `meson_pwm_calc()` computes clock rate and high/low counts; `meson_pwm_data` differentiates older and newer IP revisions by clock-parent strategy and support for constant/polarity bits; channel clocks are constructed dynamically with `clk_mux`, `clk_divider`, and `clk_gate`.
- Dependencies/integration: DT match data selects legacy hard-coded parents, DT-indexed parents, or direct SoC clocks; shared `REG_MISC_AB` writes are spinlock-protected.
- Risks/study notes: on hardware without polarity support, inverted mode is emulated by swapping duty meaning and `get_state()` cannot recover true requested polarity; disabled inverted output may be emulated with an almost-100% waveform.
