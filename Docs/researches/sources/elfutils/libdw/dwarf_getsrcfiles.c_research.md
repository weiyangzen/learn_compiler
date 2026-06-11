# Research: sources/elfutils/libdw/dwarf_getsrcfiles.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_getsrcfiles.c`
Fetches or caches the source file table for a CU. It handles normal CUs via `DW_AT_stmt_list`, split units via `.dwo` line table offset zero or skeleton fallback, and protects state with `cu->src_lock`. Integration role is the file-table side of line-program decoding; risks are the `(void *)-1` sentinel for permanent failure and the split-unit fallback rules.
