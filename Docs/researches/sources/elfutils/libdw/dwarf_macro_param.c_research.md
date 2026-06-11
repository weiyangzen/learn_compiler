# Research: sources/elfutils/libdw/dwarf_macro_param.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_macro_param.c`
Returns the `idx`th synthetic `Dwarf_Attribute` operand for a macro record. It depends on `libdw_macro_nforms` and attribute arrays constructed during macro iteration. Risk is only out-of-range access.
