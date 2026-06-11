# Research: sources/elfutils/libdw/dwarf_func_inline.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_func_inline.c`
Provides convenience queries around inline-function DIEs: `dwarf_func_inline` decodes `DW_AT_inline`, and `dwarf_func_inline_instances` walks CU scopes to find `DW_TAG_inlined_subroutine` DIEs whose `DW_AT_abstract_origin` points at the target function. It depends on `libdwP.h` helpers like `dwarf_attr`, `dwarf_formref_die`, `dwarf_tag`, and `__libdw_visit_scopes`. Study note: return values are tri-state-ish (`0`, `1`, `-1` for declared-not-inlined), and instance discovery aborts on bad origin resolution.
