# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-prologue.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-prologue.c`
Purpose: stress-test prologue analysis with a hand-written function that saves many register classes in varied stack slots. Important symbols: `innerfunc`, extern/asm-defined `excessiveprologue`, and the large inline assembly block with `.gnu.sgstubs`, mixed `stp/str/stur` and matching reloads; dependencies are AArch64 assembler and debugger prologue scanners. Integration/risk/study: this is directly about unwinder/prologue-decoder correctness across scalar and SIMD register saves; risks are assembler syntax dependence and any mismatch between hand-coded frame shape and GDB heuristics.
