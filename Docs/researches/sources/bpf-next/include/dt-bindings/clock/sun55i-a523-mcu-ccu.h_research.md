# Research: sources/bpf-next/include/dt-bindings/clock/sun55i-a523-mcu-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun55i-a523-mcu-ccu.h`
Purpose: MCU-side CCU IDs for A523 audio/DSP/NPU/timer/DMA/RISC-V subdomain. Important symbols: MCU-local audio PLL derivatives, bus clocks for DSP/NPU/RISC-V, and MCU timer/PWM clocks. Dependencies/integration: separate provider from main and R CCUs, intended for auxiliary processor or MCU subsystem. Risks/study: bus and functional clocks are interleaved; cross-domain consumers must not use these IDs against the main A523 CCU.
