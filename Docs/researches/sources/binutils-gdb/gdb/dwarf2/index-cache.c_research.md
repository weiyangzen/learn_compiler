# Research: sources/binutils-gdb/gdb/dwarf2/index-cache.c

Source group: `group-000298-7fb4471b2dcb`
Grouped report: `Docs/researches/groups/group-000298-7fb4471b2dcb_research.md`

## `sources/binutils-gdb/gdb/dwarf2/index-cache.c`
- Purpose: runtime cache manager for serialized `.gdb-index` files keyed by build ID, plus CLI plumbing for `set/show index-cache`.
- Important symbols:
  - `debug_index_cache` and `index_cache_debug(...)`: gated tracing.
  - `index_cache_directory`: user-configurable cache location.
  - `global_index_cache`: singleton cache object.
  - `index_cache_store_context`: captures main-thread-only state needed to later write cache content from worker context.
  - `index_cache_resource_mmap`: `mmap`-backed holder for cached index contents on platforms with `sys/mman.h`.
  - CLI handlers: `show_index_cache_command`, `set_index_cache_enabled_command`, `set_index_cache_directory_command`, `show_index_cache_stats_command`.
- Dependencies: build IDs (`build-id.h`), DWZ side files, recursive directory creation, `write_dwarf_index`, CLI command registration, main-thread detection, and optionally `scoped_mmap`.
- Integration role:
  - Store path: `index_cache_store_context` snapshots build IDs and directory, validates prerequisites, then `store()` calls `write_dwarf_index(..., GDB_INDEX)`.
  - Lookup path: `index_cache::lookup_gdb_index` maps an on-disk cache file into memory and returns an `array_view`.
  - User control: `INIT_GDB_FILE(index_cache)` registers maintenance/UI commands and initializes default cache dir.
- Risks:
  - Cache writes are disabled if either objfile or DWZ file lacks a build ID; caching is all-or-nothing for that target.
  - Lookup only supports `.gdb-index` (`INDEX4_SUFFIX`), not `.debug_names`; cache policy is format-specific.
  - The store context depends on being constructed on the main thread; misuse elsewhere trips `gdb_assert`.
- Study notes: stats counters are not updated here; readers elsewhere must call `hit()` / `miss()`. The “show index-cache” path tweaks formatting via `in_show_index_cache_command`.
