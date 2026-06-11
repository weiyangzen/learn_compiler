# Research: sources/bpf-next/arch/mips/fw/sni/sniprom.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/fw/sni/sniprom.c`
Purpose: SNI RM PROM wrappers, memory discovery, and cmdline import. Key symbols: PROM vector macros, `_prom_putchar/_prom_getenv/_prom_get_memconf/_prom_get_hwconf`, `prom_putchar()`, `prom_getenv()`, `prom_get_hwconf()`, `sni_mem_init()`, `prom_init()`. Dependencies/integration: on 64-bit it calls 32-bit PROM entries through `call_o32`; memory banks come from PROM plus board-type fixups; cmdline is concatenated from PROM argv. Risks/study: fixed PROM vector addresses and handcrafted bank translation are platform-fragile; cmdline import again uses unbounded `strcat()`.
