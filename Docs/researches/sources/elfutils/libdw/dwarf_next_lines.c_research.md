# Research: sources/elfutils/libdw/dwarf_next_lines.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_next_lines.c`
Iterates `.debug_line` units by offset, returning next table offset plus optional matching CU, files, and lines. For pre-DWARF5 units it linearly searches CUs to match `DW_AT_stmt_list`; for DWARF5 it can parse standalone based on ELF class address size. Risk areas are CU-to-line-table matching cost and reliance on `__libdw_getsrclines` for actual validation/parsing.
