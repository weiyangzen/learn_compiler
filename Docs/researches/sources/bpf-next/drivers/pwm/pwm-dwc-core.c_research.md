# Research: sources/bpf-next/drivers/pwm/pwm-dwc-core.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-dwc-core.c`
- Purpose: shared core logic for Synopsys DesignWare PWM timer blocks, exported in namespace `dwc_pwm`.
- Important symbols: `__dwc_pwm_configure_timer()` converts duty/high/low times into timer load counts, forces user-defined PWM mode, and handles enable sequencing; `.apply` requires inverted polarity only; `.get_state` reads timer registers and reconstructs duty/period using `dwc->clk_ns`.
- Dependencies/integration: relies on `struct dwc_pwm` and register macros from `pwm-dwc.h`, runtime PM calls on the parent device, and `dwc_pwm_alloc()` returning a preinitialized `pwm_chip`.
- Risks: hardware cannot do 0%/100% because both high and low counts must be at least one clock period; `clk_ns` defaults to `10` in alloc and must match actual clocking assumptions from the frontend/platform.
- Study notes: this file is reusable per-controller logic; actual bus binding and MMIO mapping live in `pwm-dwc.c`.
