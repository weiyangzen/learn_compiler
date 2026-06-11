# Research: sources/bpf-next/drivers/pwm/pwm-mc33xs2410.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-mc33xs2410.c`
- Purpose: PWM driver for the NXP MC33XS2410 high-side switch over SPI, plus exported low-level register helpers.
- Important symbols/config: frequency is encoded by `PWM_FREQ_STEP` + `PWM_FREQ_COUNT`; `mc33xs2410_pwm_apply()` maps unsupported 0% cases into disable/100%-normal workarounds depending on polarity; helper functions `mc33xs2410_read_reg_ctrl/diag` and `mc33xs2410_modify_reg` are exported.
- Dependencies/integration: SPI transfers are 16-bit words with a pipelined read protocol; probe also disables the watchdog, enters normal mode, and creates an auxiliary `"hwmon"` device.
- Risks/study notes: period granularity is coarse and piecewise; configuration is explicitly non-atomic; the 0% duty workaround changes semantics depending on polarity and enabled state.
