# Research: sources/bpf-next/include/dt-bindings/mfd/stm32f7-rcc.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/mfd/stm32f7-rcc.h`
Purpose: reset/clock ID encoding for STM32F7 RCC, following the STM32F4 pattern with F7-specific buses and peripherals. Important symbols: `STM32F7_RCC_*` bus bit definitions and `STM32F7_*_RESET/CLOCK` helpers. Dependencies/integration: used by DT reset/clock consumers and the RCC provider driver. Risks/study notes: there is a visible typo, `STM32FF_RCC_AHB1_ETHMACPTP`, which means `STM32F7_AHB1_CLOCK(ETHMACPTP)` would not expand to a defined symbol; that is an actual integration hazard.
