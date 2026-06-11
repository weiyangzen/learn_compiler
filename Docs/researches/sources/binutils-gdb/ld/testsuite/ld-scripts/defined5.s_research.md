# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/defined5.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/defined5.s`
Purpose: defines `defined` at the current location after emitting one byte in `.data` and one byte in `.text`. Integration role: makes `defined` section-relative and sensitive to script section placement. Risk: exact section at the definition point is `.text`.
