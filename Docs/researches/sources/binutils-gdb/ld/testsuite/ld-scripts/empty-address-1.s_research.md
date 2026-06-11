# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/empty-address-1.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/empty-address-1.s`
Purpose: emits addresses of `__data_start` and `__data_end` from `_start`. Integration role: tests linker-defined symbols for empty or script-generated data regions. Risk: behavior depends entirely on the script and whether `.data` is empty.
