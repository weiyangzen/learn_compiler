# Research: sources/elfutils/libdw/dwarf_getsrcdirs.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_getsrcdirs.c`
Returns the directory array tail embedded behind a `Dwarf_Files` allocation, plus count. It is a thin view accessor over `dwarf_getsrcfiles` output. No major risks beyond `NULL`.
