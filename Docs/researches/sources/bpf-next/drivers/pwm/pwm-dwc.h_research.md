# Research: sources/bpf-next/drivers/pwm/pwm-dwc.h

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-dwc.h`
- Purpose: shared internal header for DesignWare PWM core/frontends.
- Important symbols: register offsets/macros for eight timers, control bits (`DWC_TIM_CTRL_EN`, `MODE_USER`, `PWM`), context structs, `struct dwc_pwm_info`, `struct dwc_pwm_drvdata`, and inline MMIO accessors.
- Dependencies/integration: imports module namespace `dwc_pwm`; consumed by both `pwm-dwc-core.c` and `pwm-dwc.c`.
- Risks: `struct dwc_pwm` stores `clk_ns` rather than a clock handle/rate, so frontends must keep that scalar accurate; all timer count limits and register layout assumptions centralize here.
- Study notes: this header is effectively the private ABI between the shared core and bus-specific wrappers.
