# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/gdb-sigterm.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/gdb-sigterm.c`
Infinite-loop inferior with `alarm(TIMEOUT + 20)` so the harness can test GDB behavior around SIGTERM/timeout handling. Important configuration is compile-time `TIMEOUT`; integration role is a long-running process with a known loop line. Risk is intentional nontermination absent signal/alarm delivery.
