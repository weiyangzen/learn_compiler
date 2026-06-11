# Research: sources/bpf-next/include/dt-bindings/clock/sun55i-a523-r-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun55i-a523-r-ccu.h`
Purpose: A523 always-on R CCU clock IDs. Important symbols: `CLK_R_AHB/APB0/APB1`, timer/PWM/SPI/UART/I2C/PPU/IR/DMA/RTC/CPUCFG bus clocks. Dependencies/integration: low-power provider for the RTC/management domain. Risks/study: more complex than earlier R CCUs due to split PPU and DMA/messagebox/spinlock coverage; still a distinct namespace.
