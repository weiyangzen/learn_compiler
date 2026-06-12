# Research: sources/gcc/gcc/testsuite/gcc.dg/sms-8.c

## Purpose
This test is a reduced test case for a bug that caused bootstrapping with -fmodulo-sched.  Related to a broken anti-dep that was not fixed by reg-moves. Covers swing modulo scheduling regressions, usually by feeding the scheduler loops whose dataflow once miscompiled or crashed.

## Important APIs/Data Structures
Defined functions: main.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes loop constructs (1 for) and 1 conditional checks.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The test fails hard on behavioral drift, so even a narrow code-generation change turns into an immediate runtime abort.

## Test/Build Signals
dg-do expects `run`. Key options: `-O2 -fmodulo-sched -fmodulo-sched-allow-regmoves -fdump-rtl-sms --param sms-min-sc=1`.
