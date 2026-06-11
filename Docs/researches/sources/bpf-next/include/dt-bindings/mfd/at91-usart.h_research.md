# Research: sources/bpf-next/include/dt-bindings/mfd/at91-usart.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/mfd/at91-usart.h`
Purpose: mode selection constants for AT91 USART DT bindings. Important symbols: `AT91_USART_MODE_SERIAL` and `AT91_USART_MODE_SPI`. Dependencies/integration: lets a single IP block be described in DT as either serial or SPI mode. Risks/study notes: tiny surface area, but wrong mode value changes the entire functional personality of the block.
