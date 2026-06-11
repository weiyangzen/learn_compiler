# Research: sources/elfutils/libdw/dwarf_getscopes.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_getscopes.c`
Finds lexical/inlined scope DIEs containing a PC, returning a heap array from innermost to outer scopes and optionally appending the abstract inline origin scope chain. It uses two `__libdw_visit_scopes` traversals with `pc_match`, `pc_record`, and `origin_match`, plus `dwarf_haspc` and `DW_AT_abstract_origin`. Key risk is complex control flow around inline instances spanning CUs; study note: `a.inlined` tracks depth of the innermost concrete inline scope.
