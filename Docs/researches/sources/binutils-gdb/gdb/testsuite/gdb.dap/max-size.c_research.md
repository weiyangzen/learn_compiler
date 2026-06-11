# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/max-size.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/max-size.c`
Purpose: tests maximum string-size truncation for string-like values. `the_string` is an array, not a pointer, specifically so GDB’s `is_string_like` path applies. Integration role is DAP presentation-size limits.
