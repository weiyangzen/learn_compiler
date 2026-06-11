# Research: sources/binutils-gdb/sim/testsuite/cris/c/fdopen2.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/fdopen2.c`
Simpler `fdopen` test that wraps stdout (`fd 1`) and writes a known line, then prints `pass`; a disabled block documents missing stdin redirection coverage. This mainly validates that stream creation over existing descriptors works for output.
