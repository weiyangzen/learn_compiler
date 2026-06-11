# Research: sources/binutils-gdb/sim/testsuite/cris/c/freopen2.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/freopen2.c`
Tests redirecting `stdin` from a normal file after first creating content by reopening `stderr` to that file. The program only verifies that `getc` reads `'A'`, so it is a narrow but direct stdin-redirection smoke test.
