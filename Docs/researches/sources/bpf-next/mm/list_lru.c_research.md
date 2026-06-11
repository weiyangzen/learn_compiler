# Research: sources/bpf-next/mm/list_lru.c

Source group: `group-004004-6f1d19efd38f`
Grouped report: `Docs/researches/groups/group-004004-6f1d19efd38f_research.md`

## `sources/bpf-next/mm/list_lru.c`

- Purpose: Provides generic list-based LRU infrastructure used by shrinkers and reclaim code, with optional per-memcg/per-node subdivision.
- Core types/flow: `struct list_lru` owns per-node `struct list_lru_node`, each containing `struct list_lru_one`; memcg-aware mode adds `struct list_lru_memcg` objects stored in an XArray (`lru->xa`). Common operations are `list_lru_add()`, `list_lru_del()`, `list_lru_walk_one()`, and `list_lru_walk_node()`.
- Important symbols: `list_lru_register()/unregister()` maintain a global `memcg_list_lrus` list; `lock_list_lru_of_memcg()` resolves the correct per-node/per-memcg bucket and handles reparenting races; `__list_lru_walk_one()` runs the isolate callback protocol (`LRU_RETRY`, `LRU_REMOVED`, `LRU_ROTATE`, etc.).
- Memcg integration: under `CONFIG_MEMCG`, LRUs can be marked `memcg_aware`; per-memcg buckets are lazily allocated with `memcg_list_lru_alloc()`, reparented on cgroup teardown by `memcg_reparent_list_lrus()`, and looked up through `memcg_kmem_id()` plus XArray slots.
- Dependencies: uses shrinker IDs, memcg APIs, XArray, RCU, spinlocks, and NUMA node iteration. Local headers `slab.h` and `internal.h` suggest use by slab/shrinker internals.
- Integration role: acts as a reusable backend for reclaimable object lists. `set_shrinker_bit()` ties first-item insertion to shrinker wakeup/accounting. Exported symbols make this a shared MM subsystem utility.
- Concurrency/locking: per-bucket spinlock protects list and `nr_items`; node total uses `atomic_long_t`. Memcg teardown marks dead buckets with `LONG_MIN`, and lookup code can climb to parent memcg when racing with reparenting.
- Risks: callers must guarantee memcg lifetime for raw add/del paths; incorrect callback behavior in `list_lru_walk_*()` can violate restart assumptions. The `LONG_MIN` dead-marker protocol is subtle and must stay consistent with lock/RCU ordering.
- Study notes: read `__list_lru_walk_one()` first to understand callback semantics, then `lock_list_lru_of_memcg()` and `memcg_reparent_list_lrus()` for the tricky lifetime/reparenting behavior.
