# Research: sources/bpf-next/arch/m68k/kernel/bootinfo_proc.c

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/kernel/bootinfo_proc.c`
Purpose: preserve bootinfo records and expose them via `/proc/bootinfo`. Key symbols: `save_bootinfo()`, `bootinfo_tmp`, `bootinfo_copy`, `bootinfo_read()`, `init_bootinfo_procfs()`. Integration/risk/study: called early before allocator/proc are available, then finalized at `arch_initcall`; size is capped at 1536 bytes and oversized bootinfo is dropped.
