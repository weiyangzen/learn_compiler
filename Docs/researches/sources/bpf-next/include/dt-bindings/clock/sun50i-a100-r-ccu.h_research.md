# Research: sources/bpf-next/include/dt-bindings/clock/sun50i-a100-r-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun50i-a100-r-ccu.h`
Purpose: A100 “R” CCU always-on domain IDs. Important symbols: `CLK_R_APB1`, timer/TWD/PWM/PPU/UART/I2C/IR/RTC bus clocks. Dependencies/integration: separate low-power provider node from the main CCU. Risks/study: names encode both bus level and peripheral, which matters because the always-on block has its own clock topology.
