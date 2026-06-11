# Research: sources/bpf-next/drivers/pwm/pwm-mxs.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-mxs.c`
- Purpose: Freescale MXS PWM driver with per-channel active/period registers and selectable clock dividers.
- Important symbols/config: `PERIOD_CDIV()` chooses among a non-linear divider table `cdiv_shift[]`; apply computes period/duty cycles, writes `PWM_ACTIVE0` then `PWM_PERIOD0`, and sets polarity bits there.
- Dependencies/integration: MMIO + one clock + `stmp_reset_block()` during probe; number of channels comes from DT property `fsl,pwm-number`.
- Risks/study notes: probe always resets the block even if firmware may already have it running; apply leaves the clock on only while channel is enabled and returns `-EINVAL` if no divider fits the requested period.
