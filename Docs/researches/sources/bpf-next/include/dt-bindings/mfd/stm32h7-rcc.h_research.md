# Research: sources/bpf-next/include/dt-bindings/mfd/stm32h7-rcc.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/mfd/stm32h7-rcc.h`
Purpose: reset-line ID encoding for STM32H7 RCC. Important symbols: `STM32H7_RCC_*` bit positions across AHB/APB banks and `STM32H7_*_RESET(bit)` helpers; unlike F4/F7, this header only defines reset helpers, not separate clock helpers. Dependencies/integration: used by DT reset specifiers for H7 peripherals. Risks/study notes: the ID space is derived from register offsets like `0x7C * 8`, so it is tightly coupled to hardware register layout.
