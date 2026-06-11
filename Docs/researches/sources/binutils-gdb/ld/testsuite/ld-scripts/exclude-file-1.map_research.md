# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/exclude-file-1.map

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/exclude-file-1.map`
Purpose: expected linker map regex checking `EXCLUDE_FILE(*-b.o) .data .data.*` behavior. Integration role: asserts that `.data` from `exclude-file-a.o` and `.data.1` from both files appear under the specified wildcard pattern. Risk/study note: map expectations are about script matcher semantics, not code generation.
