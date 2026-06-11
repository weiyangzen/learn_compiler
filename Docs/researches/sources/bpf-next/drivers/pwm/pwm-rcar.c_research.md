# Research: sources/bpf-next/drivers/pwm/pwm-rcar.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-rcar.c`
- Purpose: Renesas R-Car MMIO PWM driver for a single channel with runtime-PM-managed clocking.
- Key pieces: register helpers for `RCAR_PWMCR` and `RCAR_PWMCNT`; `rcar_pwm_get_clock_division()` derives a divider up to `RCAR_PWM_MAX_DIVISION=24`; `rcar_pwm_set_counter()` programs `CYC0/PH0` and forbids zero values because the hardware cannot represent 0% duty.
- Behavior/integration: `request/free` wrap `pm_runtime_get_sync/put`; `apply()` only supports normal polarity, disables immediately on `!enabled`, otherwise sets `SYNC`, updates counters and clock control, clears `SYNC`, then enables output.
- Risks/study notes: shared constraint that both cycle and phase must stay nonzero means `0%` is unrepresentable; probe/remove use non-devm `pwmchip_add/remove`, so lifecycle is slightly more manual than newer drivers.
