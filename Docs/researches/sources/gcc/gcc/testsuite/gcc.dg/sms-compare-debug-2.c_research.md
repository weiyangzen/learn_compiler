# Research: sources/gcc/gcc/testsuite/gcc.dg/sms-compare-debug-2.c

## Purpose
Covers swing modulo scheduling regressions, usually by feeding the scheduler loops whose dataflow once miscompiled or crashed.

## Important APIs/Data Structures
Defined functions: main. Named aggregates struct S. Key compiler/runtime entry points include __builtin_abort. Relevant file-scope state includes struct S { int f; signed int g : 2; } a[1], c = {5, 1}, d; short b.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes loop constructs (1 while) and 1 conditional checks.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The test fails hard on behavioral drift, so even a narrow code-generation change turns into an immediate runtime abort.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O2 -fcompare-debug -fmodulo-sched`.
