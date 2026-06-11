# Research: sources/bpf-next/include/dt-bindings/clock/hi3519-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/hi3519-clock.h`
Simple Hi3519 clock ID list for major peripheral gates such as FMC, SPI, UART, PWM, DMA, Ethernet, and USB. IDs start at 1 rather than 0, so code must not assume zero-based dense numbering; integration is straightforward through the matching HiSilicon CRG driver.
