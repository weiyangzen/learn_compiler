# Research: sources/bpf-next/arch/m68k/include/asm/sun3xprom.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/sun3xprom.h`
Purpose: Sun3x PROM entry points and mapped hardware constants. Key symbols: function pointers `sun3x_putchar/getchar/...`, reboot/abort/init helpers, PROM vector addresses, map window. Integration/risk/study: board early boot/console code uses these fixed firmware hooks directly.
