# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/global.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/global.s`
Simple symbol-binding test defining `foo::` in `.data` with `data1 0`. Double-colon syntax makes `foo` global in GAS, so the file validates IA-64 symbol visibility handling. Coverage is intentionally minimal.
