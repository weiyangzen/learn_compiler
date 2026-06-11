# Research: sources/bpf-next/drivers/pwm/pwm-lpc18xx-sct.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-lpc18xx-sct.c`
- Purpose: NXP LPC18xx SCT PWM driver using unified 32-bit timer mode, one reserved event for period, and one event per requested channel for duty.
- Important symbols/config: `event_map` tracks event allocation; `lpc18xx_pwm_config()` enforces global period sharing; `lpc18xx_pwm_enable()` programs event-triggered set/clear actions and conflict resolution for 100% duty.
- Dependencies/integration: one enabled `"pwm"` clock, MMIO registers, direct `pwmchip_add/remove`.
- Risks/study notes: max simultaneous outputs are effectively 15 because event 0 is reserved for period; period changes are only allowed when at most one channel is requested; understanding SCT event routing is key.
