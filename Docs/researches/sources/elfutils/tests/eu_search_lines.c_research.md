# Research: sources/elfutils/tests/eu_search_lines.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/eu_search_lines.c`
Purpose: multithreaded stress test for CU and line-table traversal on one shared `Dwarf *`. Important symbols: global `dbg`, per-thread loop over `dwarf_nextcu`, `dwarf_getsrclines`, `dwarf_line_file`, and verification that `dwarf_linesrc` and `dwarf_filesrc` agree. Dependencies/integration: `libdw`, `pthread`. Risk: repeated full traversal from each thread produces duplicated output and intentionally stresses concurrent reader behavior. Study note: good for understanding line-table API usage patterns.
