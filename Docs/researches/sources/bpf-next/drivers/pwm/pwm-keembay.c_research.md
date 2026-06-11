# Research: sources/bpf-next/drivers/pwm/pwm-keembay.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-keembay.c`
- Purpose: Intel Keem Bay PWM driver for six channels with explicit high/low cycle counters.
- Important symbols/config: `KMB_PWM_HIGHLOW_OFFSET(ch)` stores 16-bit high and low counts; `keembay_pwm_apply()` converts ns to counts, rejects inverted polarity, and bounds both halves to `U16_MAX`.
- Dependencies/integration: MMIO registers plus one always-enabled clock acquired through devm action helpers.
- Risks/study notes: no protection against first-period mixed old/new output after duty changes; lead-in/repeat fields are hardwired to infinite-repeat, zero-leadin each apply.
