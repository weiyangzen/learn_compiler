# Research: sources/bpftrace/tests/opaque.cpp

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/opaque.cpp`
- Purpose: comprehensive tests for `util::OpaqueValue`, a byte-buffer value type with slicing, concatenation, conversion, comparison, and hashing support.
- Important symbols: `OpaqueValue::alloc`, `string`, `from`, `slice`, `bitcast`, `count`, `hash`, `operator+`, comparison operators, and copy behavior for small vs large payloads.
- Dependencies: `util/opaque.h`, `<cstring>`, `<numbers>`, STL containers/strings, `gtest`.
- Integration role: exercises a likely core container for map keys/values and other binary payloads where typed interpretation is layered on raw bytes.
- Risks/study notes: bounds violations throw `std::bad_alloc`, which is unusual for logical range errors; copy semantics intentionally differ between inline-small storage and shared backing storage for larger allocations.
