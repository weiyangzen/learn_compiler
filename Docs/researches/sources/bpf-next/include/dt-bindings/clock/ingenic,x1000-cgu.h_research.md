# Research: sources/bpf-next/include/dt-bindings/clock/ingenic,x1000-cgu.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/ingenic,x1000-cgu.h`
X1000 CGU binding mirrors the later Ingenic pattern: external/PLL roots, CPU and bus clocks, MMC muxing, storage/serial/I2C/UART timers, RTC, and audio PLL nodes. The header comment explains the ordering strategy, which is the best guide for understanding how driver tables likely line up with the enum.
