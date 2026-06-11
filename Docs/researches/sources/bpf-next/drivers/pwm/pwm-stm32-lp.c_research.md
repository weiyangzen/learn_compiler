# Research: sources/bpf-next/drivers/pwm/pwm-stm32-lp.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-stm32-lp.c`
- Purpose: PWM driver for STM32 low-power timers, supporting either one waveform output or multiple dedicated compare channels depending on parent LPTIMER capabilities.
- Key pieces: `stm32_pwm_lp_update_allowed()` enforces shared-timer restrictions when multiple compare channels exist; `stm32_pwm_lp_compare_channel_apply()` handles per-channel enable/polarity changes and honors the documented post-write delay requirement based on prescaler and clock.
- Behavior/integration: `apply()` may disable the timer to change `CFGR` prescaler or waveform polarity, writes `ARR` and `CMP/CCRx`, polls `ISR` for write completion (`ARROK`/`CMPOK`), enables compare outputs, and starts continuous mode with `CNTSTRT`.
- Risks/study notes: sharing rules are strict because prescaler and ARR are common resources; suspend refuses if any PWM consumer left a channel enabled.
