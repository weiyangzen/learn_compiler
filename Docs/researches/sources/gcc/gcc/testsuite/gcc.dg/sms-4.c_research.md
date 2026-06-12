# Research: sources/gcc/gcc/testsuite/gcc.dg/sms-4.c

## Purpose
Inspired from bitmap_or_and function in sbitmap.c. Covers swing modulo scheduling regressions, usually by feeding the scheduler loops whose dataflow once miscompiled or crashed.

## Important APIs/Data Structures
Defined functions: main. Relevant file-scope state includes int a[5] = { 0, 1, 0, 0, 0 }; int b[5] = { 0, 1, 0, 1, 0 }; int c[5] = { 0, 0, 1, 1, 0 }; int dst[5] = { 0, 0, 0, 0, 0 }.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes loop constructs (1 for) and 1 conditional checks.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The test fails hard on behavioral drift, so even a narrow code-generation change turns into an immediate runtime abort.

## Test/Build Signals
dg-do expects `run`. Key options: `-O2 -fmodulo-sched -fmodulo-sched-allow-regmoves -fdump-rtl-sms`; `-O2 -fmodulo-sched -fmodulo-sched-allow-regmoves -fdump-rtl-sms --param sms-min-sc=1`.
