# Research: sources/binutils-gdb/gprofng/src/MemObject.h

Source group: `group-000470-b2184d33735e`
Grouped report: `Docs/researches/groups/group-000470-b2184d33735e_research.md`

## `sources/binutils-gdb/gprofng/src/MemObject.h`
Declares `MemObj` as a `Histable` subclass, with `MemorySpace` as a friend and simple identity accessors. `get_type()` returns `MEMOBJ`, `get_name()` returns a duplicated string via `dbe_strdup`, and both `get_addr()`/`get_index()` expose the stored `id`.

This header depends on `Histable.h` and `util.h`. Study note: `name`/`id` are not declared here, so they are inherited from the histable base hierarchy and this class acts mostly as a typed wrapper.
