# Research: sources/binutils-gdb/gdb/testsuite/gdb.server/reconnect-ctrl-c.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.server/reconnect-ctrl-c.c`
Purpose: long-sleeping inferior for reconnect and interrupt (`Ctrl-C`) scenarios. Important symbol: `main` looping `sleep(1)` 30 times; dependency `unistd.h`. Integration role: supplies a predictable interrupt window; risk is time-based flakiness if the harness is slow.
