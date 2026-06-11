# Research: sources/bpf-next/arch/mips/fw/arc/arc_con.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/fw/arc/arc_con.c`
Purpose: registers an ARC PROM-backed console. Key symbols: `prom_console_write()`, `prom_console_setup()`, `arc_cons`, `arc_console_init()`. Dependencies/integration: uses `prom_putchar()` and only enables the console when `prom_flags & PROM_FLAG_USE_AS_CONSOLE`; registered via `console_initcall()`. Risks/study: newline translation is explicit (`\n` -> `\r\n`); no buffering or bounds logic beyond character-at-a-time writes.
