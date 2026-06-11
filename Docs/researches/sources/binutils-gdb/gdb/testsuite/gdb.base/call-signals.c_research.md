# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/call-signals.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/call-signals.c`
Purpose: inferior-function-call testcase in the presence of signals. Important symbols are `handle_signal`, `gen_signal`, `stop_one`, `stop_two`, and `null_hand_call`; integration role is giving GDB safe places to inject hand calls and then observe signal delivery.
