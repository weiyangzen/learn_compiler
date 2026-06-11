# Research: sources/bpf-next/arch/mips/include/uapi/asm/cachectl.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/cachectl.h`
- UAPI constants for `cacheflush`/`cachectl` operations.
- Important symbols: `ICACHE`, `DCACHE`, `BCACHE`, `CACHEABLE`, `UNCACHEABLE`; comment notes `cachectl(2)` itself is not supported and returns `ENOSYS`.
- Study note: still ABI-relevant despite partial implementation.
