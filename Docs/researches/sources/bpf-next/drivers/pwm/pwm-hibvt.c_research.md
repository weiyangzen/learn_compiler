# Research: sources/bpf-next/drivers/pwm/pwm-hibvt.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-hibvt.c`
- Purpose: HiSilicon BVT PWM controller driver with per-channel period/duty registers and optional re-enable quirk after updates.
- Important symbols/config: `struct hibvt_pwm_soc` provides `num_pwms` and `quirk_force_enable`; `hibvt_pwm_config()` derives period/duty from clock rate in MHz; control bits live in `PWM_CTRL_ADDR(x)` with enable/polarity/keep flags.
- Dependencies/integration: platform MMIO + one clock + one reset control; DT compatibles select SoC-specific channel counts and quirk behavior.
- Risks/study notes: arithmetic is coarse because conversion uses MHz/kHz scaling; probe keeps the clock enabled for lifetime until remove; `quirk_force_enable` implies hardware latching problems on some variants.
