# Research: sources/bpf-next/mm/slab.h

Source group: `group-004016-c6160793c0a7`
Grouped report: `Docs/researches/groups/group-004016-c6160793c0a7_research.md`

## `sources/bpf-next/mm/slab.h`
- Purpose: internal slab allocator header defining the core `struct slab`, `struct kmem_cache`, helper APIs, feature flags, and cross-subsystem hooks for SLUB/slab internals.
- Important symbols: `struct freelist_counters`, `struct slab`, `struct kmem_cache`, `page_slab()/slab_folio()/slab_page()`, `kmalloc_slab()`, `cache_has_sheaves()`, `slab_obj_exts()` family, `cache_vmstat_idx()`, `slab_want_init_on_alloc()/free()`, and debug/sysfs helpers.
- Configuration surface: many layout and helper paths are conditional on `CONFIG_64BIT`, freelist ABA support, `CONFIG_MEMCG`, `CONFIG_SLAB_OBJ_EXT`, `CONFIG_SYSFS`, `CONFIG_SLUB_DEBUG`, `CONFIG_KASAN_GENERIC`, `CONFIG_HARDENED_USERCOPY`, `CONFIG_SLAB_FREELIST_RANDOM`, and others.
- Dependencies and integration: this is a structural bridge between `struct page`/folios, kmalloc caches, memcg hooks, KASAN/KMSAN/KFENCE, sysfs/debugfs, RCU freeing, and slab debugging. The `SLAB_MATCH` assertions enforce field overlay with `struct page`.
- Risks: layout assumptions are critical. The `struct slab` overlay, atomic freelist/counter packing, optional ABA-safe cmpxchg, and tagged metadata access are all easy places for subtle ABI or memory-ordering bugs. Many helpers only make sense under specific config combinations.
- Study notes: start with `struct slab` and the compile-time assertions, then `struct kmem_cache`, then `kmalloc_slab()` and the object-index helpers. The `slab_obj_exts()` path is the clearest example of how slab metadata is multiplexed with memcg/KASAN concerns.
