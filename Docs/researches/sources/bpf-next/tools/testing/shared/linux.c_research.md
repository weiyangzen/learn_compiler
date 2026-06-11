# Research: sources/bpf-next/tools/testing/shared/linux.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/shared/linux.c`
Purpose: substantial userspace emulation of slab/cache allocation helpers and related kernel-ish behavior for shared structure tests. Important symbols: `kmem_cache_*` APIs, bulk alloc/free paths, callback injection (`kmem_cache_set_callback`), sheaf helpers, global counters `nr_allocated/preempt_count/test_verbose`, and self-check `test_kmem_cache_bulk()`. Dependencies/integration: uses pthread mutexes, userspace malloc/posix_memalign, `urcu` atomics, and kernel-like structs from shared headers. Risks/study notes: semantics are intentionally approximate; callback/deferred-failure behavior around `__GFP_DIRECT_RECLAIM` and object reuse thresholds (`nr_objs > 10 || align`) are test harness policy, not kernel-accurate implementation.
