# Research: sources/bpf-next/mm/kasan/tags.c

Source group: `group-004002-acc9844e4789`
Grouped report: `Docs/researches/groups/group-004002-acc9844e4789_research.md`

## `sources/bpf-next/mm/kasan/tags.c`
- Purpose: common tag-mode infrastructure for optional alloc/free stack collection and stack-ring storage.
- Important symbols/config: boot params `kasan.stacktrace=` and `kasan.stack_ring_size=`, static key `kasan_flag_stacktrace`, global `stack_ring`, `kasan_init_tags()`, `kasan_save_alloc_info()`, `kasan_save_free_info()`.
- Dependencies: static branches, memblock allocation, stack depot, atomic ring index, rwlock synchronization with report-side walkers.
- Integration role: producers of tag-mode history used later by `report_tags.c`; also controls whether stack collection is enabled at all.
- Risks: ring insertion is lock-coordinated but still lossy by design; entries can be overwritten, and `STACK_RING_BUSY_PTR` is used as an in-place busy marker, so correctness depends on careful cmpxchg sequencing.
- Study notes: `save_stack_info()` stores size, stack handle, free/alloc bit, and pointer/tag identity into a circular buffer. If memblock allocation of the ring fails, stack collection is disabled.
