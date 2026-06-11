# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/provide-2.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/provide-2.s`
Purpose: defines `foo`, then emits a word referencing global `baz`, then aligns. Integration role: creates both existing and referenced symbols for `PROVIDE` resolution tests. Risk: `baz` is only declared, not defined here.
