# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/killed-outside.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/killed-outside.c`
Purpose: process killed externally while threads exist. Important symbols: global `pid`, barrier, `all_started`, worker `fun`, long sleeps. Integration role: exposes PID to the harness and keeps both main and worker alive long enough for outside termination. Risk: time-based only.
