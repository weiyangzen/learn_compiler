# Research: sources/bpf-next/drivers/pwm/pwm-imx27.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-imx27.c`
- Purpose: fuller i.MX27+ PWM driver with readable state, prescaler computation, FIFO handling, and an erratum workaround.
- Important symbols/config: `pwm_imx27_apply()` calculates prescale/period/sample values, manages FIFO fullness, and handles `ERR051198`; `imx->duty_cycle` caches duty when hardware is disabled and unreadable.
- Dependencies/integration: bulk clock handling for `"ipg"` and `"per"`, MMIO access, single-channel PWM core integration.
- Risks/study notes: disabled output always goes low regardless of polarity; the erratum workaround uses IRQ disabling and carefully timed back-to-back SAR writes, which is the core complexity to study here.
