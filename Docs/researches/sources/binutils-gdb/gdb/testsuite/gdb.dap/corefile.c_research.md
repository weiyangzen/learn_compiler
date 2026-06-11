# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/corefile.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/corefile.c`
Purpose: deliberate crash generator for corefile-based DAP tests. `main -> foo -> bar -> baz`, and `baz()` calls `abort()` from `<stdlib.h>`; `global_var` gives a global-scope symbol. Integration role is stable backtrace and corefile creation.
