# Research: sources/bpf-next/drivers/pwm/pwm-mtk-disp.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-mtk-disp.c`
- Purpose: MediaTek display/backlight PWM driver for several SoC-specific display PWM blocks.
- Important symbols/config: `struct mtk_pwm_data` gives enable/con0/con1/commit/bls_debug register layout; `mtk_disp_pwm_apply()` derives `clk_div`, `period`, and `high_width`, optionally toggling commit or BLS debug bits depending on variant.
- Dependencies/integration: requires `"main"` and `"mm"` clocks; single PWM channel; DT compatible selects register map variant.
- Risks/study notes: only normal polarity is supported; clock enable/disable is tracked by a private `enabled` flag rather than solely hardware state; some SoCs need manual double-buffer/commit handling before reads or writes.
