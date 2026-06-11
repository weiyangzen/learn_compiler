# Research: sources/binutils-gdb/gold/testsuite/pr22266_main.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/pr22266_main.c`
Purpose: runtime checker for the previous file. It validates dereferencing `p_int_from_a_2` yields `0x11223344` and `hello()` returns `"Hello, world!"`; integration is an end-to-end check of relocated read-only data and string-offset correctness. Risk/study: any failure likely indicates linker relocation/merging issues, not source bugs.
