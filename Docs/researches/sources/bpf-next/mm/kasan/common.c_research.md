# Research: sources/bpf-next/mm/kasan/common.c

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/kasan/common.c`
Common KASAN runtime shared across modes. It handles slab/page poison and unpoison paths, stack collection, per-task enable/disable for generic/SW-tags, object tag assignment, large allocation handling, mempool hooks, vmalloc bulk unpoison helpers, and generic allocation/free bookkeeping.

Important symbols include `kasan_save_stack()`, `kasan_set_track()`, `__kasan_[un]poison_pages()`, `__kasan_slab_alloc/free()`, `__kasan_kmalloc[_large|_krealloc]()`, and `__kasan_mempool_*()`. Dependencies are the private KASAN API in `kasan.h`, slab internals, stack depot, task state, and KFENCE bypasses.

Integration role is the allocator-facing half of KASAN: slab/page allocators call these hooks to maintain poisoned state and metadata. Risks center on mode-specific semantics: generic mode uses per-object metadata and quarantine, tag-based modes rely on pointer/memory tags, and constructor/RCU caches need stable tag reuse. Study note: `assign_tag()` and the split between redzone poisoning versus alloc/free metadata are key to understanding mode differences.
