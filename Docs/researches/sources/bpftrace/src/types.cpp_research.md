# Research: sources/bpftrace/src/types.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/types.cpp`
Implements bpftrace’s concrete type behavior: stringification (`typestr`, stream operators), compatibility/equality/order for `SizedType`, factory helpers (`CreateInt*`, `CreatePointer`, `CreateStack`, etc.), builtin-name lookup, array normalization, and type promotion for integers, tuples, records, pointers, and map-aggregate pseudo-types. It depends on `Struct` layout metadata, `AsyncEvent` buffer/cgroup/timestamp structs for ABI-sized types, and `FatalUserException` for bounds failures. Integration-wise, this is the core semantic type engine used by parsing, type checking, map metadata, and output formatting. Risks: compatibility and ordering are intentionally different in places (records compare by position for ordering but by field-name lookup for compatibility), `CreateBuffer()` size includes metadata headroom, and pointer promotion rebuilds address space from the new pointee path, so subtle ABI or inference bugs here propagate widely. Study the promotion rules and `normalize_array_to_sized_type()` first; they encode several non-obvious language semantics.
