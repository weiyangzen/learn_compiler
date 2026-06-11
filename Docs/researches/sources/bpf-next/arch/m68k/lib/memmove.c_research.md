# Research: sources/bpf-next/arch/m68k/lib/memmove.c

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/lib/memmove.c`
Provides exported `memmove()` with explicit forward-copy and backward-copy paths based on `dest < src`, so overlap is handled correctly. It mirrors `memcpy`’s alignment peeling and `CONFIG_M68000` odd-source fallback, but uses simple C loops instead of inline asm for the 32-bit bulk path. Study point: correctness depends on the directional split and pointer-end adjustment in the backward path.
