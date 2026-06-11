# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-pseudo-unwind-legacy.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-pseudo-unwind-legacy.c`
C harness for the legacy pseudo-unwind assembly. It declares `caller`, wraps it in `caller_trampoline` forced to ARM mode with `__attribute__((target("arm")))`, then passes the result to `break_here_c`. Integration role is ensuring the test executes in ARM state and provides a C breakpoint site. The interesting semantics remain in the paired assembly.
