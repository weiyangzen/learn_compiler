# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/objstack.hpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/objstack.hpp`
Declares the opaque `objstack` API: create, destroy, and aligned zeroed allocation. It depends only on `size_t` and forward-declared `bt2c::Logger`, making it a lightweight allocator interface for parser-side code. Study note: semantics are intentionally arena-like, so callers should assume allocations live until `objstack_destroy()`.
