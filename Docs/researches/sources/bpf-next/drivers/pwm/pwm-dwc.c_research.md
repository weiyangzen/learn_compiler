# Research: sources/bpf-next/drivers/pwm/pwm-dwc.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-dwc.c`
- Purpose: PCI frontend for the DesignWare PWM core, supporting Intel Elkhart Lake-class devices.
- Important symbols: `ehl_pwm_info` describes number/size of PWM sub-blocks; `dwc_pwm_init_one()` allocates one `pwm_chip` per MMIO slice; suspend/resume saves raw timer context in each `dwc_pwm.ctx[]`.
- Dependencies/integration: PCI enable/iomap, shared `dwc_pwm_alloc()` core helper, runtime PM, and PCI ID table mapping device `0x4bb7`.
- Risks: suspend refuses if any PWM is enabled by a consumer; no visible clock discovery/update to override `dwc->clk_ns`, so correctness depends on assumed timing model in shared core; multiple chips are multiplexed from one PCI BAR.
- Study notes: the split between this frontend and `pwm-dwc-core.c` is architectural, not functional.
