# Research: sources/bpf-next/mm/slub.c

Source group: `group-004018-392a95f9d380`
Grouped report: `Docs/researches/groups/group-004018-392a95f9d380_research.md`

## `sources/bpf-next/mm/slub.c`

- **Purpose:** Core Linux SLUB allocator implementation. This file owns cache sizing, slab/page allocation, object freelist management, per-CPU fastpaths, NUMA-aware partial-slab handling, debug/hardening hooks, bulk alloc/free, `kmalloc`/`kfree`/`krealloc`/`kvmalloc` frontends, and cache lifecycle (`kmem_cache_init`, create/shrink/shutdown, sysfs/debugfs exposure).

- **Important symbols and data paths:** `enum slab_flags` overlays slab state on page flags (`SL_locked`, `SL_partial`, `SL_pfmemalloc`). Fastpath storage is built around `struct slab_sheaf`, `struct slub_percpu_sheaves`, and per-node `struct node_barn`; slowpath state uses `struct kmem_cache_node` partial/full lists. Core freelist helpers are `freelist_ptr_encode/decode`, `get_freepointer`, `set_freepointer`, `slab_update_freelist`, and `get_freelist_nofreeze`. Main allocation/free entry points are `slab_alloc_node`, `___slab_alloc`, `slab_free`, `__slab_free`, `kmem_cache_alloc_*`, `__kmalloc_*`, `kfree`, `kfree_nolock`, `krealloc_node_align_noprof`, and `__kvmalloc_node_noprof`.

- **Configuration gates:** Behavior changes heavily under `CONFIG_SLUB_DEBUG`, `CONFIG_SLUB_TINY`, `CONFIG_NUMA`, `CONFIG_SLAB_OBJ_EXT`, `CONFIG_MEMCG`, `CONFIG_MEM_ALLOC_PROFILING`, `CONFIG_SLAB_FREELIST_HARDENED`, `CONFIG_SLAB_FREELIST_RANDOM`, `CONFIG_KASAN_GENERIC`, `CONFIG_KFENCE`, `CONFIG_SLUB_RCU_DEBUG`, `CONFIG_SLUB_STATS`, `CONFIG_HARDENED_USERCOPY`, `CONFIG_DEBUG_FS`, and `SLAB_SUPPORTS_SYSFS`. `slab_debug=` / `slub_debug=` kernel params are parsed here and can enable redzones, poisoning, tracking, tracing, or failslab selectively by cache name.

- **Integration role:** This is the allocator layer beneath generic kernel allocation APIs and directly coordinates with the page allocator (`alloc_frozen_pages*`, `free_frozen_pages*`), memory accounting (`memcg_*`, vmstat updates), sanitizers (`kasan_*`, `kmsan_*`, `kcsan`), leak/debug tooling (`kmemleak`, `stackdepot`, `debugobjects`, `kunit`), RCU, CPU hotplug, node hotplug, sysfs/debugfs, and tracing (`trace/events/kmem.h`).

- **Concurrency model:** The file documents a strict lock order: `cpu_hotplug_lock` -> `slab_mutex` -> per-cpu sheaf lock / barn lock / node `list_lock` -> `slab_lock` -> `object_map_lock`. Fastpaths try to stay local with `local_trylock` on sheaves; remote or overflow cases use barns or partial lists; slab freelists are updated locklessly with cmpxchg when supported, otherwise under `slab_lock`. `kmalloc_nolock()`/`kfree_nolock()` are special constrained paths for NMI/raw-lock contexts.

- **Debugging and hardening:** Visible code contains full object-layout validation (`check_object`, `check_pad_bytes`, `slab_pad_check`), alloc/free provenance tracking via `struct track`, freelist hardening/randomization, redzones, poison patterns, usercopy region validation, and detailed slab validation/reporting (`validate_slab_cache`, sysfs/debugfs trace views).

- **Notable implementation themes:** This version emphasizes the new **sheaf/barn** caching model: per-CPU sheaves cache object pointers, per-node barns exchange full/empty sheaves, and partial slabs are a slower shared fallback. `calculate_sizes()` is central: it decides object layout, freepointer placement, optional metadata placement, alignment, slab order, and whether in-object slab extensions fit.

- **Risks / sharp edges:** High configuration complexity means behavior differs materially across builds; correctness depends on subtle state transitions between full/partial/frozen slabs and on whether metadata lives inside or outside objects. The `!allow_spin`/NMI paths intentionally give up capabilities and may defer frees. Recursive allocation avoidance around slab object extensions and sheaf allocation is delicate. NUMA, memcg charging, and hotplug callbacks all interact with allocator metadata and increase race surface.

- **Study notes:** Read in this order: file header lock/state commentary -> freelist encoding/update helpers -> debug object layout comments -> slab object extension helpers -> sheaf/barn refill/flush paths -> `allocate_slab`/`___slab_alloc` -> `__slab_free` -> `kmalloc`/`kfree` frontends -> cache creation (`calculate_sizes`, `do_kmem_cache_create`) -> shrink/hotplug/sysfs/debugfs. The long comment above `check_pad_bytes()` is the best reference for per-object memory layout.
