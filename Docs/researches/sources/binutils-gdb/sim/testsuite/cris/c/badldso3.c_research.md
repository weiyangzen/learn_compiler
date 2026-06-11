# Research: sources/binutils-gdb/sim/testsuite/cris/c/badldso3.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/badldso3.c`
Another loader-failure variant, pointing PT_INTERP at `/compilercheck.x` and running with `--sysroot=$pwd`. It confirms the simulator resolves interpreters through sysroot and still emits the expected failure path.
