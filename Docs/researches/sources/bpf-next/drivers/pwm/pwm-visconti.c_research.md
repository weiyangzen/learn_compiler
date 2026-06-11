# Research: sources/bpf-next/drivers/pwm/pwm-visconti.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-visconti.c`
- Purpose: Toshiba Visconti four-channel PWM driver with a fixed 1 MHz input clock and shadowed register updates.
- Key pieces: per-channel registers are `PIPGM_PCSR` (period), `PIPGM_PDUT` (duty), and `PIPGM_PWMC` (divider/polarity); divider is chosen as a power-of-two shift via `fls(period >> 16)`.
- Behavior/integration: `apply()` disables by zeroing `PCSR`, clamps period to the hardware maximum `(0xffff << 3) * 1000 ns`, converts to microsecond-based ticks, encodes polarity in `PIPGM_PWMC_PWMACT`, and writes mode/duty/period.
- Risks/study notes: `get_state()` always reports `enabled = true` and does not inspect whether `PCSR` is zero, so disabled-state reconstruction looks incomplete from the visible code.
