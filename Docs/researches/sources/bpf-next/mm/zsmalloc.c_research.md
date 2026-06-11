# Research: sources/bpf-next/mm/zsmalloc.c

Source group: `group-004023-c8b4e7d6235a`
Grouped report: `Docs/researches/groups/group-004023-c8b4e7d6235a_research.md`

## `sources/bpf-next/mm/zsmalloc.c`
- Purpose: compressed-object allocator built from size classes and chained “zspages”; main concepts are object handles (`location_to_obj`, `handle_to_obj`), `struct size_class`, `struct zspage`, free-object linking via `struct link_free`, and public APIs like `zs_malloc()`, `zs_free()`, `zs_obj_read_*()`, `zs_obj_write()`, `zs_compact()`, `zs_create_pool()`.
- Integration: depends on `zpdesc.h` for page overlay helpers, updates zone stat `NR_ZSPAGES`, exposes a shrinker for internal compaction, optionally supports migration/compaction through `movable_operations`, and creates debugfs class stats under `CONFIG_ZSMALLOC_STAT`.
- Risks/study notes: lock hierarchy is strict (`page_lock -> pool->lock -> class->lock -> zspage->lock`); objects may span pages, so read/write/copy paths have careful kmap ordering; size-class merging means many requested sizes share one class; deferred free and migration paths are complex and highly concurrency-sensitive.
