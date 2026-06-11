# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/exclude-file-4.map

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/exclude-file-4.map`
Purpose: expected map where `.data` excludes `*-b.o` and `.data.*` excludes `*-a.o`, so each object contributes one section kind. Integration role: checks per-pattern exclusion partitioning. Risk: relies on output map showing both kept inputs distinctly.
