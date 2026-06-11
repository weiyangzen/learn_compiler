# Research: sources/bpf-next/arch/mips/bcm63xx/dev-uart.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/dev-uart.c`
Purpose: register UART0/UART1 platform devices. Important symbols: `bcm63xx_uart_register()`, two static `bcm63xx_uart` devices/resources. Dependencies: regset/IRQ helpers and CPU capability checks. Integration: board registration uses board flags to expose one or both UARTs. Study note: UART1 exists only on 3368/6358/6368 in this code.
