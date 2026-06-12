# Research: sources/gcc/gcc/testsuite/gcc.dg/sms-6.c

## Purpose
Covers swing modulo scheduling regressions, usually by feeding the scheduler loops whose dataflow once miscompiled or crashed.

## Important APIs/Data Structures
Defined functions: main. Relevant file-scope state includes int a[100], b[100], c[100].

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes loop constructs (3 for) and 1 conditional checks.

## Dependencies
Target or harness constraints are encoded through directives such as /* { dg-require-effective-target size32plus } */.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The test fails hard on behavioral drift, so even a narrow code-generation change turns into an immediate runtime abort.

## Test/Build Signals
dg-do expects `run`. Key options: `-O2 -fmodulo-sched -fdump-rtl-sms --param sms-min-sc=1`; `-O2 -fmodulo-sched -fdump-rtl-sms --param sms-min-sc=1 -fmodulo-sched-allow-regmoves -fno-sched-pressure`. Target-support filters or skip/xfail rules are active for this case.
