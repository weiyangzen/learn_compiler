# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/global.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/global.c`
Purpose: tests access to nested anonymous static globals. `global` is a file-scope static aggregate containing `x` and nested anonymous struct member `y.x2`, both set before `BREAK`. Integration role is DAP global-variable enumeration and nested field path handling.
