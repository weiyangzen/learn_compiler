# Research: sources/babeltrace/src/plugins/ctf/common/metadata/int-range.hpp

Source group: `group-000027-c0a9d2f3efe3`
Grouped report: `Docs/researches/groups/group-000027-c0a9d2f3efe3_research.md`

## `sources/babeltrace/src/plugins/ctf/common/metadata/int-range.hpp`
- Purpose: defines an inclusive integer interval abstraction used throughout metadata mapping/selector logic.
- Important symbols: `IntRange<ValT>`, aliases `UIntRange` and `SIntRange`, `makeTemp()`, `contains()`, `intersects()`, and ordering/equality operators.
- Behavior: stores inclusive lower/upper bounds; normal construction asserts `lower <= upper`, while `makeTemp()` skips validation for temporary or intermediate use.
- Dependencies: only `common/assert.h`.
- Integration role: serves as the element type inside `IntRangeSet`, which in turn backs integer mappings and selector range checks in the IR.
- Risks/study notes: range validity is enforced only by debug assertion in the validated constructor. Ordering is lexicographic by `(lower, upper)`, which is suitable for `std::set` storage but does not imply disjointness or interval-tree semantics.
