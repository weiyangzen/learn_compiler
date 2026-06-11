# Research: sources/binutils-gdb/gprof/search_list.c

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/search_list.c`
Purpose: appends path-list entries into a linked search list.

Important symbols: `search_list_append` splits on `PATH_SEP_CHAR`, allocates variable-sized nodes, and preserves append order.

Dependencies/integration: used for source lookup (`-I`, `GPROF_PATH`) and any other path search lists.

Risks/study notes: empty path components are preserved as zero-length strings rather than normalized.
