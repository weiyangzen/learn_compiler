# Research: sources/bpf-next/arch/mips/loongson2ef/common/mem.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/mem.c`
Purpose: registers RAM with `memblock` and optionally programs CPU address windows. `prom_init_memory()` adds low memory from `memsize`, computes an address-window size from `memsize + highmemsize` when `CONFIG_CPU_SUPPORTS_ADDRWINCFG`, and adds highmem on 64-bit builds. Integration role is early physical memory discovery; risk lies in bit-size calculation using `fls/ffs`, which is compact but easy to misread.
