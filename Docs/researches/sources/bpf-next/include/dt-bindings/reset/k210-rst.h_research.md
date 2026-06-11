# Research: sources/bpf-next/include/dt-bindings/reset/k210-rst.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/k210-rst.h`
Purpose: Kendryte K210 SYSCTL soft-reset bit indices. Important symbols: ROM/DMA/AI/DVP/FFT/GPIO/SPI/I2S/I2C/UART/AES/FPIOA/timer/WDT/SHA/RTC. Dependencies: none. Integration: DTS reset consumers or drivers use these bit positions against `K210_SYSCTL_SOFT_RESET`. Risks/study: comment says values were taken from the vendor SDK, which is the provenance of the ABI.
