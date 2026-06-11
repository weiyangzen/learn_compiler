# Research: sources/bpf-next/include/dt-bindings/clock/amlogic,s4-peripherals-clkc.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/amlogic,s4-peripherals-clkc.h`
Extensive S4 peripheral/media clock index header covering RTC/CEC, video clocks, VPU/VDEC/HEVC, SD/eMMC, PWM, demod, HDCP, and many system gates. It integrates as the S4 DT/provider ABI; the main risk is manual maintenance of a huge mixed namespace, and the visible symbol `CLKID_RTC_32K_XATL` is worth noting as an unusual spelling that consumers must match exactly.
