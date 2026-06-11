# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/bt-inner.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/bt-inner.c`
Purpose: one TU in a backtrace-with-missing-debug-info scenario. `no_debug_info()` calls extern `function_breakpoint_here()`. Integration role is that this object can be built without debug info while still participating in the call stack.
