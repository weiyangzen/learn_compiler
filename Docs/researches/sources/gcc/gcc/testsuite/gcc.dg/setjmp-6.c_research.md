# Research: sources/gcc/gcc/testsuite/gcc.dg/setjmp-6.c

## Purpose
PR69569. Exercises GCC handling of setjmp/longjmp state so optimization does not corrupt nonlocal control transfer, local liveness, or signal-driven recovery.

## Important APIs/Data Structures
Defined functions: fun2. Named aggregates struct str. Headers pulled in: setjmp.h. Relevant file-scope state includes jmp_buf buf.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result. The visible shape includes loop constructs (2 for, 1 while). Self-recursive structure is part of the scenario for fun2. Nonlocal control transfer is central: execution saves state and may resume through setjmp/longjmp rather than ordinary return edges.

## Dependencies
Direct textual dependencies are setjmp.h. Target or harness constraints are encoded through directives such as /* { dg-require-effective-target indirect_jumps } */.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The main regression risk is optimizer motion across setjmp state or longjmp edges, which can invalidate locals, saved masks, or recovery control flow.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O3`. Target-support filters or skip/xfail rules are active for this case.
