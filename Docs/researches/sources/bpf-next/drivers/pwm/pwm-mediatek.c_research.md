# Research: sources/bpf-next/drivers/pwm/pwm-mediatek.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-mediatek.c`
- Purpose: general-purpose MediaTek PWM driver using the waveform API and per-channel clocks, with many SoC-specific register-layout variants.
- Important symbols/config: `struct pwm_mediatek_of_data` captures channel count, register offsets, `pwm45_fixup`, and optional 26 MHz clock-select register; waveform conversion computes `clkdiv`, `width`, and `thres`; write path reference-counts clocks and writes channel enable bits in a shared top register.
- Dependencies/integration: requires `"top"`, `"main"`, and per-channel `"pwmN"` clocks with exclusive rate locks; DT match table supplies layout data for many SoCs.
- Risks/study notes: cached per-channel clock rates are central to both rounding and reverse conversion; `enable = 0` can mean either fully disabled or too-small duty, so `fromhw` reports a minimal period with zero duty rather than “disabled”.
