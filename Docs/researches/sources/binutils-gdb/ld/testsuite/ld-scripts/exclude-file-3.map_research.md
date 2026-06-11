# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/exclude-file-3.map

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/exclude-file-3.map`
Purpose: expected map with `EXCLUDE_FILE(*-b.o) *(.data .data.*)` plus a `#failif` rejecting any `exclude-file-b` data contribution. Integration role: negative assertion harness for exclusion precedence. Risk: useful study case for map-file tests using both positive and negative regexes.
