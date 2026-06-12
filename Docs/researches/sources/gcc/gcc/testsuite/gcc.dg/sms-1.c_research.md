# Research: sources/gcc/gcc/testsuite/gcc.dg/sms-1.c

## Purpose
The same test as loop-3c.c.  It failed on ia64 due to not handling of subreg in the lhs that is fixed. Covers swing modulo scheduling regressions, usually by feeding the scheduler loops whose dataflow once miscompiled or crashed.

## Important APIs/Data Structures
Defined functions: main. Headers pulled in: limits.h. Relevant file-scope state includes void * a[255].

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes loop constructs (1 while, 1 do) and 2 conditional checks.

## Dependencies
Direct textual dependencies are limits.h.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The test fails hard on behavioral drift, so even a narrow code-generation change turns into an immediate runtime abort.

## Test/Build Signals
dg-do expects `run`. Key options: `-O2 -fmodulo-sched -fmodulo-sched-allow-regmoves -fdump-rtl-sms`.
