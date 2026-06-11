# Research: sources/bpf-next/arch/arm/include/debug/stm32.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/debug/stm32.S`
Purpose: STM32 USART early debug backend covering several STM32 families. Important symbols/config: offset selection by `CONFIG_STM32*DEBUG_UART`, status bits `STM32_USART_TC/TXE`, and generic `addruart`/poll/send macros. Dependencies/integration: standard backend for `debug.S`. Risks/study: register offsets differ across families; the compile-time split is the key thing to verify when studying board configs.
