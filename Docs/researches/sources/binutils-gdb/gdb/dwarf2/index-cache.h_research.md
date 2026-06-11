# Research: sources/binutils-gdb/gdb/dwarf2/index-cache.h

Source group: `group-000298-7fb4471b2dcb`
Grouped report: `Docs/researches/groups/group-000298-7fb4471b2dcb_research.md`

## `sources/binutils-gdb/gdb/dwarf2/index-cache.h`
- Purpose: declarations for DWARF index cache storage/lookup and the resource lifetime model for cached index blobs.
- Important symbols:
  - `index_cache_resource`: polymorphic RAII base for mapped/allocated cached index backing storage.
  - `index_cache_store_context`: captures `enabled`, directory, `dwarf2_per_bfd*`, objfile build ID, and optional DWZ build ID for deferred store.
  - `index_cache`: mutable cache manager with directory, enabled flag, lookup, and hit/miss counters.
  - `global_index_cache`: global instance.
- Dependencies: `gdb::array_view`, `std::unique_ptr`, `std::optional`, `bfd_build_id`, and `dwarf2_per_bfd`.
- Integration role: separates main-thread capture from later background write execution; also provides a uniform lookup API returning memory plus its owner object.
- Risks:
  - `lookup_gdb_index` returns a view whose lifetime depends entirely on `index_cache_resource_up`; callers must preserve that object.
  - Hit/miss accounting is manual and conditional on `enabled()`, so disabled-cache behavior can mask read attempts.
- Study notes: `index_cache` befriends `index_cache_store_context`, so the context directly snapshots otherwise-private state instead of using a stable immutable config object.
