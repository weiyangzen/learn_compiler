# Research: sources/binutils-gdb/gprofng/src/MemorySpace.cc

Source group: `group-000470-b2184d33735e`
Grouped report: `Docs/researches/groups/group-000470-b2184d33735e_research.md`

## `sources/binutils-gdb/gprofng/src/MemorySpace.cc`
Implements dynamic memory-object type registration plus per-view memory-object resolution. `MemorySpace` owns a `HashMap<uint64_t, MemObj*>`, resolves its type through the static `dyn_memobj` registry, parses an index expression with `dbeSession->ql_parse`, lazily materializes `MemObj` instances in `lookupMemObject()`, and synthesizes user-facing names in `createMemObject()`.

Static APIs (`mobj_define`, `mobj_delete`, `getMemObjects`, `getMachineModelMemObjs`, `get_filter_keywords`) integrate memory-object definitions with the session, index-object registry, and filter UI metadata. Visible risks: global mutable state (`dyn_memobj`, `ordlist`) is process-wide and never cleaned up here, and the destructor calls `free(msindex_exp)` even though `msindex_exp` is declared as `Expression*`, which is an unsafe ownership mismatch unless `ql_parse` returns `malloc`-managed memory.
