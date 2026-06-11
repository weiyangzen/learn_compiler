# Research: sources/bpf-next/drivers/video/backlight/lm3630a_bl.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/lm3630a_bl.c`
Larger TI LM3630A backlight driver supporting two banks, optional PWM dimming, optional IRQ reporting, and DT/fwnode child-bank parsing when platform data is absent. Core areas are `lm3630a_chip_init()`, per-bank `update_status/get_brightness`, `lm3630a_pwm_ctrl()`, and `lm3630a_parse_bank()` which maps LED sinks to bank A/B control modes. Dependencies are regmap, optional enable GPIO, PWM framework, optional IRQ/workqueue path, and legacy `lm3630a_platform_data`. Risks/study notes: the interrupt path only logs status after a debounce delay, bank/source validation is nontrivial, and many brightness writes first clear sleep bits before programming.
