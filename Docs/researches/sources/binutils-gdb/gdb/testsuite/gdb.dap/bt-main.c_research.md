# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/bt-main.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/bt-main.c`
Purpose: main TU for the backtrace test. It defines `function_breakpoint_here()`, calls `no_debug_info()`, and returns. Study note: the split across TUs is the important setup for mixed-symbol backtraces.
