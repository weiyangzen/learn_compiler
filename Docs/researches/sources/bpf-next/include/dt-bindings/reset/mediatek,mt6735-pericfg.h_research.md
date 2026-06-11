# Research: sources/bpf-next/include/dt-bindings/reset/mediatek,mt6735-pericfg.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mediatek,mt6735-pericfg.h`
Purpose: MT6735 PERICFG reset IDs. Important symbols: UARTs, BTIF, PWM, AUXADC, DMA, IR, thermal, MSDC, I2C, USB, and `SPI0`. Dependencies: none. Integration: DTS reset consumers use these with the peripheral reset provider. Risks/study: numbering crosses from `RST0` into `RST1`, but remains flattened.
