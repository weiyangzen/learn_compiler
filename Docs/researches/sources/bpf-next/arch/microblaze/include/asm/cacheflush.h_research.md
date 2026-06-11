# Research: sources/bpf-next/arch/microblaze/include/asm/cacheflush.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/cacheflush.h`
Purpose: MicroBlaze cache API surface over function pointers in global `mbc`. It provides icache/dcache enable/flush/invalidate macros, `flush_dcache_page/folio`, `flush_cache_page`, and executable-page `copy_to_user_page()` synchronization. Risk/study note: comments state D-cache is write-through, but some callers still use flush/invalidate hooks for JFFS2 and exec correctness.
