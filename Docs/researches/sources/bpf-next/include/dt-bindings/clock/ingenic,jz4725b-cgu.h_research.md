# Research: sources/bpf-next/include/dt-bindings/clock/ingenic,jz4725b-cgu.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/ingenic,jz4725b-cgu.h`
JZ4725B CGU binding provides a flat clock ID list spanning external sources, PLL, core buses, multimedia blocks, MMC muxing, timers, RTC, and PHY. It is a stable index ABI for the Ingenic CGU driver; study by following the rough top-down clock-tree progression from `EXT/OSC32K/PLL` into bus clocks and then peripheral gates.
