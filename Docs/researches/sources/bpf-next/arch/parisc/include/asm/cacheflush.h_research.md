# Research: sources/bpf-next/arch/parisc/include/asm/cacheflush.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/cacheflush.h`
Public cache-flush API surface for PA-RISC, including local/global flush declarations, `flush_icache_range`, vmap flush hooks, and dcache/icache page helpers. It depends on TLB and MM headers plus out-of-line asm implementations; risk centers on VIPT aliasing and the expensive whole-cache fallbacks for vmap ranges.
