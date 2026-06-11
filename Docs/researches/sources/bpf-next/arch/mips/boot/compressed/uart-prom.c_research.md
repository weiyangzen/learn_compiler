# Research: sources/bpf-next/arch/mips/boot/compressed/uart-prom.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/boot/compressed/uart-prom.c`
Purpose: zboot `putc()` backend that delegates to firmware/arch `prom_putchar()`. Integration: used when platform early PROM output is already available. Study note: keeps decompressor serial support decoupled from UART hardware details.
