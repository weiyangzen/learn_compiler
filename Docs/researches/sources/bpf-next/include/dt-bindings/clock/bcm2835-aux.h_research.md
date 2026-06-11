# Research: sources/bpf-next/include/dt-bindings/clock/bcm2835-aux.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/bcm2835-aux.h`
Purpose: BCM2835 auxiliary peripheral clock indices. Important symbols: `UART`, `SPI1`, `SPI2`, and `CLOCK_COUNT`. Dependencies/integration: used by the aux clock provider for the mini-UART and aux SPI blocks. Risks/study notes: minimal flat ABI; small enough that off-by-one mistakes are easy to catch.
