# Research: sources/binutils-gdb/gnulib/import/fpucw.h

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/fpucw.h`
Purpose: manipulate x87 FPU control-word precision to make `long double` operations behave safely on x86-family targets. Non-x86 builds degrade to no-ops.

Important symbols: `fpucw_t`, `FPU_PC_MASK`, `FPU_PC_DOUBLE`, `FPU_PC_EXTENDED`, `GET_FPUCW`, `SET_FPUCW`, `BEGIN_LONG_DOUBLE_ROUNDING`. The implementation uses inline asm `fnstcw` and `fldcw`.

Dependencies: GNU C or clang on `__i386__`/`__x86_64__`. Integration role is support code for `frexp.c` long-double mode and any other numerics code that must temporarily force extended precision.

Risks/study notes: this only targets x87 precision control, not SSE semantics. Because it mutates process/thread floating state, callers must keep the begin/end pairing correct.
