# Research: sources/bpf-next/drivers/pwm/pwm-sun4i.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-sun4i.c`
- Purpose: Allwinner sun4i-family PWM driver supporting several SoC variants with optional prescaler bypass and direct module-clock bypass output.
- Key pieces: per-SoC `sun4i_pwm_data` selects channel count and bypass features; `sun4i_pwm_calculate()` chooses between direct clock bypass or regular prescaled counter mode and searches the `prescaler_table`; control bits are channel-multiplexed in a shared `PWM_CTRL_REG`.
- Behavior/integration: `apply()` enables the mod clock on first activation, possibly uses direct-clock bypass when requested settings match, otherwise updates prescaler and `PWM_CH_PRD`, gates the channel clock, and on disable waits one full prior period before clearing enable/gating bits.
- Risks/study notes: direct bypass ignores normal PWM completion semantics; prescaler encoding includes invalid table entries and a special “no prescaler” case, so the calculation path is easy to misread.
