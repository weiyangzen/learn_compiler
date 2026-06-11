# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/valgrind-infcall-2.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/valgrind-infcall-2.c`
A simple long-lived inferior-call target that just `sleep(60)`s in `main`. It exists to provide a stable paused process under Valgrind while GDB performs inferior calls or attach-like actions. The only dependency is `unistd.h`; risk is timeout sensitivity.
