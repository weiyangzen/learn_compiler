# Research: sources/gcc/gcc/testsuite/gcc.dg/setjmp-2.c

## Purpose
PR middle-end/17813. Exercises GCC handling of setjmp/longjmp state so optimization does not corrupt nonlocal control transfer, local liveness, or signal-driven recovery.

## Important APIs/Data Structures
Defined functions: segv_handler, is_addressable, main. Named aggregates struct sigaction. Key compiler/runtime entry points include __builtin_longjmp, __builtin_setjmp. Headers pulled in: setjmp.h, signal.h, stdlib.h. Relevant file-scope state includes static jmp_buf segv_jmpbuf.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes loop constructs (1 while) and 1 conditional checks. Nonlocal control transfer is central: execution saves state and may resume through setjmp/longjmp rather than ordinary return edges.

## Dependencies
Direct textual dependencies are setjmp.h, signal.h, stdlib.h.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The main regression risk is optimizer motion across setjmp state or longjmp edges, which can invalidate locals, saved masks, or recovery control flow.

## Test/Build Signals
dg-do expects `run`. Key options: `-O -fomit-frame-pointer`; `-O -fomit-frame-pointer -march=i386`.
