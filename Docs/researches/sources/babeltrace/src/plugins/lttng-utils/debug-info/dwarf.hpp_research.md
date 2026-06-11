# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/dwarf.hpp

Source group: `group-000035-9448c09a59f9`
Grouped report: `Docs/researches/groups/group-000035-9448c09a59f9_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/dwarf.hpp`
- Purpose: declares the lightweight DWARF wrapper types and helper APIs.
- Important symbols/config: `bt_dwarf_cu` stores current/next CU offsets and header size; `bt_dwarf_die` stores the owning CU, current `Dwarf_Die *`, and traversal depth semantics.
- Dependencies/integration: this header abstracts libdw details away from `bin-info.cpp`.
- Risks/study notes: the documented `bt_dwarf_die_next()` behavior is intentionally non-generic: a newly created DIE starts at depth 0 and `next()` enters the first child level, matching the plugin’s assumption that interesting function DIEs live below the CU root.
