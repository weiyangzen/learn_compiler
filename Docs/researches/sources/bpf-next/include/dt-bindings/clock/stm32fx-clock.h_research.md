# Research: sources/bpf-next/include/dt-bindings/clock/stm32fx-clock.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/stm32fx-clock.h`
Purpose: STM32F4/F7 clock binding indices for non-SYSCLOCK-derived clocks and secondary DT binding indices. Important symbols: `END_PRIMARY_CLK` and `END_PRIMARY_CLK_F7` delimit generations; some IDs are reused semantically across F4/F7 extensions like DSI or SPDIF. Dependencies/integration: comments explicitly tie these constants to `st,stm32-rcc.yaml` secondary-index usage. Risks/study: this is not a flat RCC gate list; it is a binding-layer selector space, so treating values as raw register bits would be wrong.
