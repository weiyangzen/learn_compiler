# Research: sources/bpf-next/arch/m68k/sun3/prom/printf.c

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/m68k/sun3/prom/printf.c`
Purpose: tiny PROM `printf` used before normal consoles are up. It formats into `ppbuf` with optional KGDB packet mode, otherwise sends chars via `prom_putchar()` and inserts CR before LF. Study note: if `CONFIG_KGDB` and initialized, output semantics change from PROM console to remote packet transport.
