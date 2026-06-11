# Research: sources/bpf-next/include/dt-bindings/reset/cix,sky1-system-control.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/cix,sky1-system-control.h`
Purpose: CIX SKY1 FCH/system-control reset IDs. Important symbols: function resets for I3C/UART/timer, APB resets for DMA/UART/SPI/I2C/GPIO, and XSPI resets. Dependencies: none. Integration: DTS reset-controller consumers use these IDs for the FCH block. Risks/study: names encode reset domain (`FUNC`, `APB`, `SYS`), which likely implies different side effects.
