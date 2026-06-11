# Research: sources/binutils-gdb/gdb/testsuite/gdb.server/multi-ui-errors.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.server/multi-ui-errors.c`
Purpose: long-lived inferior used while testing multi-UI/server error handling. Important symbols: global `server_pid`, `main`, startup marker string `@@XX@@ Inferior Starting @@XX@@`; dependencies are `unistd.h` and `sys/types.h` for `getppid`/`pid_t`. Integration role: exposes gdbserver PID and keeps the process alive for ~120 seconds; risk is timing dependence if harness assumes the startup print or sleep window.
