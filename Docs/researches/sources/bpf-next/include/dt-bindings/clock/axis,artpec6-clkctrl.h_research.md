# Research: sources/bpf-next/include/dt-bindings/clock/axis,artpec6-clkctrl.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/axis,artpec6-clkctrl.h`
Purpose: ARTPEC-6 clock controller indices. Important symbols: CPU, NAND, Ethernet, DMA, SD, I2S, UART, I2C, SPI, timers, and `ARTPEC6_CLK_NUMCLOCKS`. Dependencies/integration: simple integer ABI for the ARTPEC-6 clock driver and DTS consumers. Risks/study notes: flat namespace with an explicit count sentinel; unlike newer ARTPEC headers it does not model internal CMU structure.
