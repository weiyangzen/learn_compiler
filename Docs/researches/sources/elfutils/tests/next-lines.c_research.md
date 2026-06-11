# Research: sources/elfutils/tests/next-lines.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/next-lines.c`
Purpose: `get-lines.c` equivalent using `dwarf_next_lines` rather than `dwarf_nextcu` + `dwarf_getsrclines`. Important symbols: iterates each `Dwarf_Lines` block, prints per-line address/path/flags, and cross-checks `dwarf_linesrc` vs `dwarf_line_file`/`dwarf_filesrc`. Dependencies: `libdw` `dwarf_next_lines` and line accessor APIs. Integration role: covers incremental line-table iteration entrypoint while preserving the same consistency checks as the older API path. Risks/study notes: largely duplicates `get-lines.c`, so divergences between the two are useful study targets; still breaks on first mismatch.
