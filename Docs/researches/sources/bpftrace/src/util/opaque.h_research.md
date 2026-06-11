# Research: sources/bpftrace/src/util/opaque.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/opaque.h`
Defines `OpaqueValue`, a type-erased owned-or-inline memory blob with allocation, copy-from-trivial/range helpers, slicing, typed `bitcast`, concatenation, and hashing. It depends on manual memory management and variant storage. Integration role: central raw-value carrier for maps, ring buffers, formatting, and tests. Risks: bounds failures throw `std::bad_alloc`, not a domain-specific error; small values are stored via `uintptr_t` inline bytes, so code relies on raw object representation; this class promises only first-order memory safety.
