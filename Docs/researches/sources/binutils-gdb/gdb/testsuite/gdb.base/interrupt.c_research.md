# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/interrupt.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/interrupt.c`
Interactive interrupt/I/O test using `unbuffer_output.c`. It optionally installs a `SIGINT` handler under `SIGNALS`, prints a prompt, then loops on `read(0, &x, 1)`, echoing input or handling EOF/EINTR; integration role is testing Ctrl-C/input interplay. Risk/study note: behavior intentionally differs with/without `SIGNALS`, and `func1` exists as extra callable symbol.
