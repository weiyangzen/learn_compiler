# Research: sources/binutils-gdb/gprofng/src/Map.h

Source group: `group-000470-b2184d33735e`
Grouped report: `Docs/researches/groups/group-000470-b2184d33735e_research.md`

## `sources/binutils-gdb/gprofng/src/Map.h`
Defines a minimal abstract template map interface with `put/get/remove`, relation-aware lookup (`REL_LT`..`REL_GT`), and optional `keySet()` / `values()` enumeration. It depends only on `vec.h` and uses raw `Vector<T>*` pointers with default `NULL` implementations.

The `destroy_map` macro encodes ownership expectations: call `values()`, `Destroy(...)`, then `delete` the map. Study note: this interface is intentionally weakly typed around ownership and iteration, so concrete map implementations must document whether returned values are borrowed or owned.
