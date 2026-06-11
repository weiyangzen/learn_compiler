# Research: sources/binutils-gdb/sim/testsuite/cris/c/append1.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/append1.c`
Regression for append-mode file I/O: writes one line with `"w+"`, reopens with `"a+"`, appends another line, then rereads and checks concatenation. It exercises stdio-to-syscall integration and is useful when open-flag mapping differs from Linux semantics.
