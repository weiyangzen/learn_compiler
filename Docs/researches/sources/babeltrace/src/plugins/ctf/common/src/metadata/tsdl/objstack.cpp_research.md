# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/objstack.cpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/objstack.cpp`
Implements a simple append-only object stack allocator with linked nodes, 8-byte alignment, zeroed allocations, geometric growth, and poison filling on node free. `objstack_create()`, `objstack_destroy()`, `objstack_append_node()`, and `objstack_alloc()` form the whole interface, with logging on allocation failures. Integration role is likely parser/scanner arena-style allocation; risks are lack of per-object frees, monotonic memory growth until destroy, and C-style manual management across mixed C/C++ code.
