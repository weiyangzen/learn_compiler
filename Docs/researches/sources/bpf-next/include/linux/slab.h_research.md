# Research: sources/bpf-next/include/linux/slab.h

Source group: `group-003812-1e35eff4f3e3`
Grouped report: `Docs/researches/groups/group-003812-1e35eff4f3e3_research.md`

## `sources/bpf-next/include/linux/slab.h`
- **Purpose:** Main slab/kmalloc allocator API header. It defines cache flags, cache creation interfaces, alignment rules, kmalloc bucket logic, and the allocation/free entry points used by the rest of the kernel.
- **Important symbols/configuration:** `_slab_flag_bits`, `SLAB_*` flags, `ZERO_SIZE_PTR`, `struct kmem_cache_args`, `kmem_cache_create()`, `KMEM_CACHE()`, `KMEM_CACHE_USERCOPY()`, `kmalloc_type()`, `kmalloc_index()`, `kmalloc()/kzalloc()/kcalloc()/krealloc()/kvmalloc()/kvcalloc()/kvfree()`, `KMALLOC_*` sizing constants, `kmalloc_caches`, `RANDOM_KMALLOC_CACHES_NR`, `CONFIG_MEMCG`, `CONFIG_ZONE_DMA`, `CONFIG_SLUB_TINY`, `CONFIG_RANDOM_KMALLOC_CACHES`, `CONFIG_SLAB_BUCKETS`.
- **Dependencies:** GFP/memory-allocation core, KASAN, memcg, RCU, workqueues, alloc tagging, list LRU, overflow helpers.
- **Integration role:** This is the generic allocator contract exposed to almost all kernel code. It also encodes allocator policy selection: slab cache vs large alloc, reclaimable vs DMA vs memcg buckets, alignment guarantees, usercopy whitelisting, and optional per-cache sheaves.
- **Risks:** A lot of behavior depends on config and compile-time constants. `kmalloc()` has compile-time fast paths that differ from dynamic-size paths. `SLAB_TYPESAFE_BY_RCU` comments describe subtle correctness requirements. `ZERO_SIZE_PTR` is intentionally non-NULL. Cache selection via `kmalloc_type()` is flag-sensitive and now includes randomized cache families.
- **Study notes:** The most useful reading path is: cache flags -> `kmem_cache_args` -> `kmem_cache_create()` generic dispatch -> kmalloc bucket sizing/type selection -> convenience allocators. The comments around `SLAB_TYPESAFE_BY_RCU` and `sheaf_capacity` are especially operational.
