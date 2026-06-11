# Research: sources/elfutils/libdw/dwarf_highpc.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_highpc.c`
Fetches `DW_AT_high_pc`, including DWARF4’s offset-from-lowpc encoding, and integrates through skeleton DIEs for split compile units. Dependencies are `dwarf_attr[_integrate]`, `dwarf_formaddr`, `dwarf_lowpc`, and `dwarf_formudata`. Risk is semantic ambiguity of high_pc form; this code handles only address or unsigned-offset cases.
