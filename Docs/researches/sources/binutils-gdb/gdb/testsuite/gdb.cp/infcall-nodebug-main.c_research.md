# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/infcall-nodebug-main.c

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/infcall-nodebug-main.c`
Purpose: executable counterpart for calling into a no-debug library. Symbols/deps: declares external `foo(void)` but does not call it. Role/risks/notes: debugger is expected to initiate the call, not the program.
