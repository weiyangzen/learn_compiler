# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_uart.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_uart.h`
Purpose: declares UART device registration by port index. `bcm63xx_uart_register(unsigned int id)` is the only entry point and integrates board init with UART0/UART1 exposure. Risks/study: callers need CPU-aware validation because some parts map `UART1` to `0`/absent in the CPU tables.
