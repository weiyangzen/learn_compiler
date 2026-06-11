# Research: sources/babeltrace/src/cpp-common/bt2c/vector.hpp

Source group: `group-000015-fe203a7ae47d`
Grouped report: `Docs/researches/groups/group-000015-fe203a7ae47d_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/vector.hpp`
Purpose: provides a fast unordered-remove helper for `std::vector`.

Important symbols/configuration: `vectorFastRemove(vec, idx)` moves `vec.back()` into `vec[idx]` when `idx` is not already the last element, then `pop_back()`s.

Dependencies: `<vector>` and `common/assert.h` for the debug bounds check.

Integration role: utility for hot paths where element order is irrelevant and erase-by-swap is preferable to shifting tail elements.

Risks: this intentionally destroys ordering. It also requires `T` to be move-assignable for the fast path.

Study notes: behavior mirrors GLib’s `remove_index_fast`, making it a bridge utility for codebases mixing GLib and STL idioms.
