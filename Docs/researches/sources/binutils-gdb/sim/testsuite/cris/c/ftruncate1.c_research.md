# Research: sources/binutils-gdb/sim/testsuite/cris/c/ftruncate1.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/ftruncate1.c`
Positive `ftruncate` test: writes data, flushes, truncates the file to a shorter length via `fileno(f)`, then rereads and checks the shortened contents. It exercises syscall/libc coordination around buffered output and file size updates.
