# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-pseudo-unwind.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-pseudo-unwind.c`
Purpose: C harness for the assembly unwind test. Important symbols: extern `caller(void)`, local `break_here_c(uint64_t)`, and `main` receiving the returned value; dependency is the companion assembly file. Integration/risk/study: this supplies a C breakpoint site after the assembly call chain so GDB can inspect recovered state; risk is only link-time coupling to the assembly object.
