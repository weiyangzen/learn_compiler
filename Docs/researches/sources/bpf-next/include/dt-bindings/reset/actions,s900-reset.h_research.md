# Research: sources/bpf-next/include/dt-bindings/reset/actions,s900-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/actions,s900-reset.h`
Purpose: Actions S900 reset-line IDs. Important symbols: chip/core memory, display, GPU, I2C, NAND/SD/SPI/UART, USB, audio, GIC, DDR, and Ethernet resets. Dependencies: none. Integration: DTS reset consumers use these IDs with the S900 reset controller. Risks/study: large but still flat enum; naming often matches whole IP blocks rather than clock domains.
