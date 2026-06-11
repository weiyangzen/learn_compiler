# Research: sources/elfutils/libdw/libdw_findcu.c

Source group: `group-004711-3097eadec8ef`
Grouped report: `Docs/researches/groups/group-004711-3097eadec8ef_research.md`

## `sources/elfutils/libdw/libdw_findcu.c`
Purpose: intern and locate compilation/type units by offset or DIE address. Important symbols: `findcu_cb`, `__libdw_finddbg_cb`, `__libdw_intern_next_unit`, `__libdw_findcu`, `__libdw_findcu_addr`, `__libdw_find_split_dbg_addr`; unit creation fills caches, locks, bases, and type-unit signature hash entries. Dependencies/integration: depends on `__libdw_next_unit`, package-index lookup, `dwarf_tag`/`dwarf_attr` for DWARFv4 unit-type inference, and search trees in `Dwarf`. Risks/study notes: malformed headers are partially normalized, e.g. bad address/offset sizes default to 8; lazy unit interning under `dwarf_lock` is central to many APIs.
