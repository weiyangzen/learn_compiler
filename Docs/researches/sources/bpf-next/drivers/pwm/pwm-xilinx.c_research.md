# Research: sources/bpf-next/drivers/pwm/pwm-xilinx.c

Source group: `group-003118-c44f191772e2`
Grouped report: `Docs/researches/groups/group-003118-c44f191772e2_research.md`

## `sources/bpf-next/drivers/pwm/pwm-xilinx.c`
- Purpose: PWM implementation on top of the Xilinx AXI Timer IP using two timer channels as one PWM generator.
- Important symbols: helper conversions `xilinx_timer_tlr_cycles()` and `xilinx_timer_get_period()`, enable-state detection via `xilinx_timer_pwm_enabled()`, and `TCSR_PWM_{SET,CLEAR,MASK}` describing the supported timer mode.
- Dependencies/integration: relies on `clocksource/timer-xilinx.h` register definitions, `regmap` MMIO access, DT properties `#pwm-cells`, `xlnx,one-timer-only`, `xlnx,count-width`, and an enabled exclusive clock `s_axi_aclk`.
- Risks/study notes: file header documents known hardware/driver limits: possible one-cycle glitch when updating duty and period together, no true 100% duty cycle, normal polarity only, and forced-low disabled output; `get_state()` maps the hardware’s “period == duty” case back to 0% duty.
