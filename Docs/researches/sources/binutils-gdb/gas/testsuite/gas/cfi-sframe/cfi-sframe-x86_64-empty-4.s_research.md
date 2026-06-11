# Research: sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-empty-4.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-empty-4.s`
Test where `.cfi_undefined 7` makes `%rsp` undefined. Since SP is central for SFrame, this likely forces graceful no-output behavior.
