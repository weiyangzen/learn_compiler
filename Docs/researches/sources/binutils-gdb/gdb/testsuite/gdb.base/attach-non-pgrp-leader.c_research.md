# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/attach-non-pgrp-leader.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach-non-pgrp-leader.c`
Purpose: attach fixture involving a forked child so GDB can work with a non-process-group leader scenario. Important symbols are global `child_pid` and `marker`; integration role is exposing the child PID to the harness and keeping both processes alive in a loop.
