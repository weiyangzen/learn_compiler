# Research: sources/bpf-next/arch/mips/dec/prom/console.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/prom/console.c`
Purpose: early boot console backed by DEC PROM `prom_printf()`. Key symbols: `prom_console_write()`, `promcons`, `register_prom_console()`. Dependencies/integration: uses Linux console core with `CON_BOOT|CON_PRINTBUFFER`; write path chunks output into 80-byte temporary strings because PROM API is format-string based. Risks/study: chunking avoids overrunning the local buffer but does not add newline translation or locking.
