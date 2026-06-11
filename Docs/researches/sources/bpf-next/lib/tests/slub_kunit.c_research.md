# Research: sources/bpf-next/lib/tests/slub_kunit.c

Source group: `group-003986-4f06321c41c4`
Grouped report: `Docs/researches/groups/group-003986-4f06321c41c4_research.md`

## `sources/bpf-next/lib/tests/slub_kunit.c`
- Purpose: fault-injection and invariant tests for the SLUB allocator, focusing on redzones, poisoning, RCU frees, destruction, and nolock allocation under perf overflow.
- Important symbols: `test_kmem_cache_create()` adds `SLAB_NO_USER_FLAGS` and `SLAB_SKIP_KFENCE`; global `slab_errors`; tests like `test_clobber_zone`, `test_kfree_rcu`, `test_krealloc_redzone_zeroing`, `test_kmalloc_kfree_nolock`.
- Dependencies/config: KUnit plus internal `../mm/slab.h`; conditional coverage under `!CONFIG_KASAN` and `CONFIG_PERF_EVENTS`; uses KASAN enable/disable hooks, RCU/workqueues, and perf overflow callbacks.
- Integration role: deliberately corrupts cache objects/freepointers/redzones, calls `validate_slab_cache()`, and asserts expected error counts; also checks that cache destruction after `kfree_rcu()` paths does not produce slab errors.
- Risks/study notes: highly environment-sensitive because it relies on allocator debug features and internal SLUB behavior; several tests skip when built-in or when perf/workqueue setup cannot support the scenario.
