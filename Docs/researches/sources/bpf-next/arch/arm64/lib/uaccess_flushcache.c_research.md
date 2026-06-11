# Research: sources/bpf-next/arch/arm64/lib/uaccess_flushcache.c

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/uaccess_flushcache.c`
Cache-maintaining user-copy helpers: `memcpy_flushcache()` copies then cleans to PoP, and `__copy_user_flushcache()` performs `raw_copy_from_user()` then cleans only the copied portion. Dependencies are generic memcpy/uaccess plus `dcache_clean_pop()`. Integration is for architectures/configurations requiring cache-visible persistence/ordering after copies; risk is the assumption that destination is cacheable memory.
