# Research: sources/bpftrace/src/util/opaque.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/opaque.cpp`
Implements comparisons, ordering, hashing, and hex streaming for `OpaqueValue` byte blobs. Depends on `memcmp`-style raw-byte semantics. Integration role: lets raw map keys/values participate in maps, sorting, and debug output. Risk: ordering is lexical byte order, not typed semantic order.
