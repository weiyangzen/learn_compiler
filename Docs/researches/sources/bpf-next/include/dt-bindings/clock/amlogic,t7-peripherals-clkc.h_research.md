# Research: sources/bpf-next/include/dt-bindings/clock/amlogic,t7-peripherals-clkc.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/amlogic,t7-peripherals-clkc.h`
T7 peripheral and system clock namespace, including dual-divider RTC/CEC, DSPA/DSPB, media, SD/eMMC, SPI, SARADC, PWM, and large `SYS_*` gate coverage. It integrates as the DT/provider ABI for T7 peripheral clocks; the main risk is high coupling between provider implementation and consumers because many IDs correspond to intermediate mux/div stages rather than only leaf clocks.
