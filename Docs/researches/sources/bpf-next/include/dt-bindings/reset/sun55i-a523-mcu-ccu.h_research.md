# Research: sources/bpf-next/include/dt-bindings/reset/sun55i-a523-mcu-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun55i-a523-mcu-ccu.h`
Purpose: A523 MCU-CCU reset IDs for DSP, NPU, MCU audio, timers, DMA, and RISC-V-related blocks. Important symbols isolate the MCU-side coprocessor/reset domain from the main CCU. Dependencies/integration: separate provider for MCU subsystem resets. Risks/study notes: many lines are internal fabric/core resets rather than external peripherals, so this header is mainly relevant to firmware/coproc integration.
