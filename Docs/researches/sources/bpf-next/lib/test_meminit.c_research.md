# Research: sources/bpf-next/lib/test_meminit.c

Source group: `group-003984-1a345d8979cb`
Grouped report: `Docs/researches/groups/group-003984-1a345d8979cb_research.md`

## `sources/bpf-next/lib/test_meminit.c`
Purpose: self-test for allocator initialization guarantees across page allocator, `kmalloc`, `vmalloc`, and slab caches, including constructor, `SLAB_TYPESAFE_BY_RCU`, `__GFP_ZERO`, and bulk allocation behavior.

Important symbols/configuration: garbage-fill helpers (`fill_with_garbage*`) and `count_nonzero_bytes()` drive the assertions; `do_alloc_pages_order`, `do_kmalloc_size`, `do_vmalloc_size`, `do_kmem_cache_size`, and `do_kmem_cache_rcu_persistent` each encode a specific allocator contract. `REPORT_FAILURES_IN_FN()` standardizes per-suite logging.

Dependencies/integration: uses MM/page APIs, slab cache APIs, RCU, and vmalloc; `test_meminit_init()` runs all subtests at module load and returns `-EINVAL` on any aggregate failure.

Risks: allocator semantics vary by config and hardening features; the test assumes reallocated memory is zeroed where required and preserved for RCU-typesafe caches where required, so failures may expose config mismatches or allocator regressions. `kmem_cache_create("test_cache", ...)` is reused repeatedly but destroyed each time.

Study notes: the most informative parts are `check_buf()` and the RCU persistence test, because they spell out intended post-allocation/post-free memory visibility rules more clearly than comments elsewhere.
