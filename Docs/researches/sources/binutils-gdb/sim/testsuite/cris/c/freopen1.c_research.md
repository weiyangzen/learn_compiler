# Research: sources/binutils-gdb/sim/testsuite/cris/c/freopen1.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/freopen1.c`
Checks `freopen` on `stderr` to a file, writes through the reopened stream, then rereads the file and validates length and content. It is a useful stdio object-rebinding regression, especially for programs like flex/Ghostscript mentioned in comments.
