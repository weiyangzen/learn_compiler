# Research: sources/bpf-next/include/dt-bindings/reset/canaan,k230-rst.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/canaan,k230-rst.h`
Purpose: Canaan K230 reset-line IDs. Important symbols: CPU, AI/VPU, storage/USB/SPI/security/DMA/ISP/DPU/GPU/audio/timers/watchdogs/UART/I2C/CSI and more. Dependencies: none. Integration: DTS reset consumers use these dense IDs on the K230 reset controller. Risks/study: this is a broad SoC-wide namespace; several resets are bus/interface-specific rather than whole-IP resets.
