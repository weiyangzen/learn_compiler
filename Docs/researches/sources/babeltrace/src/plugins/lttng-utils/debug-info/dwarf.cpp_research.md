# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/dwarf.cpp

Source group: `group-000035-9448c09a59f9`
Grouped report: `Docs/researches/groups/group-000035-9448c09a59f9_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/dwarf.cpp`
- Purpose: wraps libdw with simpler compile-unit and DIE traversal helpers tailored to this plugin’s lookup patterns.
- Important symbols/config: `bt_dwarf_cu_*` manages CU iteration via `dwarf_nextcu`; `bt_dwarf_die_*` manages DIE creation/traversal, name/tag extraction, callsite file/line lookup for inlined subroutines, and address containment tests.
- Dependencies/integration: used exclusively by `bin-info.cpp` to implement DWARF-backed function/source resolution.
- Risks/study notes: traversal is cursor-mutation based, so `bt_dwarf_die_child()`/`bt_dwarf_die_next()` replace the wrapped `Dwarf_Die` in place; callers must recreate cursors for independent traversals and cannot naturally walk back to parents.
