# Research: sources/elfutils/libdw/dwarf_getsrc_die.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_getsrc_die.c`
Binary-searches a CU’s sorted line table to find the source line record covering an address. It assumes `dwarf_getsrclines` produced address-ordered lines ending with an `end_sequence` sentinel. Main risk is that lookup semantics are “last line with addr <= target, unless that row is end_sequence”.
