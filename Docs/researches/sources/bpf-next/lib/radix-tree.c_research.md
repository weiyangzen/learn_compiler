# Research: sources/bpf-next/lib/radix-tree.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/radix-tree.c`
Purpose: full radix-tree implementation, including node allocation/preload, insert/lookup/replace/delete, tag propagation, iterators, and IDR support, on top of the historical radix-tree/XArray compatibility layer.
Important symbols: allocator/preload state `radix_tree_node_cachep`, per-CPU `radix_tree_preloads`, `radix_tree_node_alloc()`, `radix_tree_preload()`/`radix_tree_maybe_preload()`; structural operations `radix_tree_extend()`, `radix_tree_shrink()`, `__radix_tree_create()`, `__radix_tree_lookup()`, `radix_tree_insert()`, `__radix_tree_replace()`, `radix_tree_delete[_item]()`; tag APIs `radix_tree_tag_set/clear/get` and iterator engine `radix_tree_next_chunk()`; IDR-specific helpers include `idr_preload()`, `idr_get_free()`, and `idr_destroy()`.
Dependencies: RCU, slab caches, per-CPU preload pools, bitmaps/tags, `xarray.h`, `idr.h`, and CPU hotplug cleanup for preload caches.
Integration role: classic indexed-pointer container and compatibility backend for code not yet fully migrated to XArray/IDR internals.
Risks: concurrency rules differ by API and are subtle, especially around RCU lookups, slot replacement, and tag visibility; internal-entry markers and `RADIX_TREE_RETRY` mean callers must use the proper dereference/retry patterns; IDR mode changes count/tag semantics.
Study notes: reading this is easiest in layers: node representation/internal markers, preload/allocation, root extension/shrinking, CRUD operations, then tag/iterator logic; many helpers exist to preserve old radix-tree semantics while sharing machinery with XArray.
