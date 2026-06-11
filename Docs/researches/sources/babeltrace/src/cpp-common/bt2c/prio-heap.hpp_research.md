# Research: sources/babeltrace/src/cpp-common/bt2c/prio-heap.hpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/prio-heap.hpp`
- Purpose: heap implementation specialized for efficient `replaceTop()` operations, replacing an older C heap API.
- Important symbols: `PrioHeap<T, CompT>`, `insert()`, `removeTop()`, `replaceTop()`, `_heapify()`, `_validate()`.
- Dependencies/integration: uses `std::vector` storage and a caller-provided comparator; meant for small, copyable element types.
- Risks/study notes: despite comments about “static-sized”, storage is dynamically resized. Comparator semantics are inverted relative to some STL conventions: `_gt(a, b)` means “a should rise above b”. Debug validation only checks that no element outranks the front element.
