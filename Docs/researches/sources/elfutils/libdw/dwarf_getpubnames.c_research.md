# Research: sources/elfutils/libdw/dwarf_getpubnames.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_getpubnames.c`
Parses `.debug_pubnames` sets, caches set boundaries in `dbg->pubnames_sets`, and iterates `Dwarf_Global` name/DIE pairs. Dependencies include unit header parsing, `.debug_info` CU offsets, and user callbacks. Integration role is legacy public-name enumeration; risks are old-format assumptions (version 2 only), linear set parsing, and brittle CU-header-size inference.
