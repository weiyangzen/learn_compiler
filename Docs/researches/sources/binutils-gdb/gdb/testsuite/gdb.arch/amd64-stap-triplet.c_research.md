# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-triplet.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-triplet.c`
Source provenance for the triplet test: `main` sets `int a = 10` and emits `STAP_PROBE1(test, triplet, a)`. Not used directly; paired assembly is the real test input. Useful only for understanding the original untweaked probe.
