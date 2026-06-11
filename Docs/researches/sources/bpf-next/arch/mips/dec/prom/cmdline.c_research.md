# Research: sources/bpf-next/arch/mips/dec/prom/cmdline.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/prom/cmdline.c`
Purpose: copies firmware argv strings into `arcs_cmdline`. Key symbols: `prom_init_cmdline()`, `prom_is_rex()`, `start_arg`, `arcs_cmdline`. Dependencies/integration: DEC `prom_init()` passes `argc/argv/magic`; REX firmware skips two leading args while non-REX skips one. Risks/study: uses repeated `strcat()` with no visible bounds checking, so correctness depends on firmware-provided argument length fitting `COMMAND_LINE_SIZE`.
