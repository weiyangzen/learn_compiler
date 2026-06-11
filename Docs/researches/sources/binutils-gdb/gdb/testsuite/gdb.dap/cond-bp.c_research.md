# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/cond-bp.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/cond-bp.c`
Purpose: compact conditional-breakpoint loop. Nested `for` loops update `acc` at a single `STOP` line. Study note: the repeated stop site with changing `i`/`j` values is ideal for testing DAP condition evaluation and hit counts.
