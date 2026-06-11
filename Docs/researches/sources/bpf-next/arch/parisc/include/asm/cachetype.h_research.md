# Research: sources/bpf-next/arch/parisc/include/asm/cachetype.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/cachetype.h`
Hard-codes `cpu_dcache_is_aliasing()` to `true`. Its integration role is to force generic MM/cache code down the conservative alias-safe path.
