# Research: sources/binutils-gdb/sim/testsuite/cris/c/badldso2.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/badldso2.c`
Same negative loader scenario, but injects a bad interpreter path via linker flag `-Wl,-dynamic-linker,/dev/null`. Study it when validating how the simulator reports unusable PT_INTERP targets.
