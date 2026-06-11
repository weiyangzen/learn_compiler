# Research: sources/bpf-next/arch/xtensa/include/asm/highmem.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/highmem.h`
Purpose: highmem and pkmap policy, including cache-color-aware pkmap allocation.
Key pieces: `PKMAP_BASE`, `LAST_PKMAP`, color helpers, per-color wait queues/indexing, local kmap index hooks, and `kmap_init()`.
Integration/risk/study: another place where D-cache aliasing shapes MM design; worth pairing with `page.h` and `cacheflush.h`.
