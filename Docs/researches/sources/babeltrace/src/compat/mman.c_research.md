# Research: sources/babeltrace/src/compat/mman.c

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/compat/mman.c`
- Purpose: Windows implementation of `bt_mmap()`, `bt_munmap()`, and mapping alignment-size query.
- Important symbols/configuration: `struct mmap_mapping` stores duplicated file and map handles plus log level; mappings are tracked in a global `GHashTable` protected by `mmap_mutex`; protection flags are translated with `map_prot_flags()`.
- Dependencies/integration: only builds on `__MINGW32__`; complements declarations in `compat/mman.h` and is consumed by `common/mmap-align.h`.
- Risks: global state plus mutex means process-wide bookkeeping must remain consistent; failure paths call `bt_common_abort()` on cleanup/mutex invariants; `bt_munmap()` depends on lookup in the hash table and ignores its `length` parameter.
- Study notes: Windows offset alignment is allocator granularity (`GetNativeSystemInfo().dwAllocationGranularity`), not page size.
