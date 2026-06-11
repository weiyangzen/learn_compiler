# Research: sources/elfutils/libdw/dwarf_whatform.c

Source group: `group-004711-3097eadec8ef`
Grouped report: `Docs/researches/groups/group-004711-3097eadec8ef_research.md`

## `sources/elfutils/libdw/dwarf_whatform.c`
Purpose: trivial accessor for `Dwarf_Attribute.form`. Important symbols: `dwarf_whatform`, returns `0` on `NULL`. Dependencies/integration: also inlined in `libdw.h`. Risks/study notes: same null-sentinel caveat as `dwarf_whatattr`.
