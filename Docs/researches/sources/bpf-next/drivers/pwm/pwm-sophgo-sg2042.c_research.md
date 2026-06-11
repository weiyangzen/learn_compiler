# Research: sources/bpf-next/drivers/pwm/pwm-sophgo-sg2042.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-sophgo-sg2042.c`
- Purpose: Sophgo SG2042/SG2044 PWM driver with a shared base implementation and per-compatible `pwm_ops`.
- Key pieces: `pwm_sg2042_set_dutycycle()` converts nanoseconds to `PERIOD/HLPERIOD` ticks capped to `U32_MAX`; SG2044 extends SG2042 with `POLARITY`, `PWMSTART`, and `OE` registers.
- Behavior/integration: SG2042 path only supports normal polarity and disables by writing both counters to zero; SG2044 path sets polarity, rewrites period/duty, toggles `PWMSTART` low to refresh, then enables output direction and start bits.
- Risks/study notes: `get_state()` is shared, so SG2044 enable/output-enable state is not reconstructed from `PWMSTART/OE`; probe marks the chip `atomic=true`, so implementations must remain sleep-free.
