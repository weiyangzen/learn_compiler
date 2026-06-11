# Research: sources/bpf-next/arch/mips/fw/arc/init.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/fw/arc/init.c`
Purpose: ARC PROM library initialization. Key symbols: global `romvec`, optional `o32_stk`, `prom_init()`. Dependencies/integration: validates `PSYSTEM_PARAMETER_BLOCK.magic`, initializes cmdline, machine identification, firmware version logging, and memory discovery. Risks/study: invalid PROM magic drops into an infinite loop after logging; on 64-bit+ARC32 builds it reserves a dedicated O32 call stack.
