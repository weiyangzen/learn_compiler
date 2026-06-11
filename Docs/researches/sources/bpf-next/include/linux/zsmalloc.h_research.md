# Research: sources/bpf-next/include/linux/zsmalloc.h

Source group: `group-003824-6ed8a4e44876`
Grouped report: `Docs/researches/groups/group-003824-6ed8a4e44876_research.md`

## `sources/bpf-next/include/linux/zsmalloc.h`
- Purpose: public API for `zsmalloc`, a compressed-memory-oriented allocator returning opaque handles instead of stable direct pointers.
- Important symbols: opaque `struct zs_pool`; `zs_create_pool()` / `zs_destroy_pool()` manage allocator instances; `zs_malloc()` returns an `unsigned long` handle and `zs_free()` frees it; `struct zs_pool_stats` currently exposes `pages_compacted`.
- Data access API: `zs_obj_read_begin()` / `zs_obj_read_end()` bracket reads through a temporary mapping or local copy; `zs_obj_read_sg_begin()` / `_end()` support scatterlist-backed reads; `zs_obj_write()` writes object contents.
- Maintenance/query API: `zs_huge_class_size()`, `zs_get_total_pages()`, `zs_compact()`, `zs_lookup_class_index()`, and `zs_pool_stats()`.
- Integration role: suited for subsystems like compressed caches where relocation/compaction matter, hence handle-based access and exported `zsmalloc_mops` movable-operations hook.
- Dependencies: only minimal type declarations here plus forward declaration of `scatterlist`; actual implementation details are hidden.
- Risks: the handle API implies object addresses are not stable. Callers must respect the begin/end read protocol and not retain transient mappings. NUMA placement is visible in `zs_malloc(..., nid)`, so wrong node choice can matter for performance.
- Study notes: unlike slab/kmalloc-style APIs, this allocator is explicitly compaction-friendly and indirection-heavy. Read code using it with “handle lifecycle” and “temporary access window” in mind.
