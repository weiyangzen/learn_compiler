# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/step-out.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/step-out.c`
Purpose: step-out fixture involving a returned aggregate. `function_breakpoint_here` returns `struct result` by value after filling `val.x`, and `main` immediately selects `.x`. Integration role is checking step-out behavior when returning structures rather than scalars.
