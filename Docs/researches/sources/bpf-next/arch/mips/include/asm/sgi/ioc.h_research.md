# Research: sources/bpf-next/arch/mips/include/asm/sgi/ioc.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/sgi/ioc.h`
- Purpose: SGI I/O controller register layouts for UART, keyboard/mouse, interrupt controller, panel/system ID, DMA select/reset/write latches, and external IO status.
- Key symbols: `struct sgioc_regs`, nested `sgioc_uart_regs`, `sgioc_keyb_regs`, `sgint_regs`, extensive interrupt/panel/reset/write bit definitions, and globals `sgioc`, `sgint`, `sgi_ioc_reset`, `sgi_ioc_write`.
- Dependencies/integration/risk: depends on SGI PI1 and platform interrupt code; comments emphasize all registers are 8-bit wide on 32-bit boundaries. Major risk is access size: word accesses are explicitly warned against.
