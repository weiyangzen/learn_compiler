# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/exclude-file-2.map

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/exclude-file-2.map`
Purpose: expected map for separate `EXCLUDE_FILE` applications to `.data` and `.data.*`. Integration role: verifies that only `exclude-file-a.o` contributes after both exclusions are applied. Risk: regex structure mirrors parser precedence.
