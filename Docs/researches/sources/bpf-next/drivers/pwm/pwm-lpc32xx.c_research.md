# Research: sources/bpf-next/drivers/pwm/pwm-lpc32xx.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-lpc32xx.c`
- Purpose: simple LPC32xx single-channel PWM driver using a small control register with period divisor and duty encoding.
- Important symbols/config: `lpc32xx_pwm_config()` derives a 1..256 period divisor and a 1..255 inverted duty encoding; enable bit is `PWM_ENABLE`, disabled output level is forced low in probe.
- Dependencies/integration: MMIO + one clock + generic platform PWM registration.
- Risks/study notes: only normal polarity is supported; arithmetic is constrained by the fixed 8-bit divisor/duty fields, so out-of-range periods return `-ERANGE`.
