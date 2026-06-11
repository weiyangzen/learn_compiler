# Research: sources/bpf-next/arch/m68k/include/asm/mcfuart.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/mcfuart.h`
Purpose: ColdFire UART hardware description and platform data. Key symbols: `struct mcf_platform_uart`, register offsets, MR/USR/UCSR/UCR/UIR bitfields, FIFO size selection. Integration/risk/study: serial driver backends consume this directly; some registers and FIFO behavior are model-specific (`CONFIG_M5272`, `CONFIG_M54xx`).
