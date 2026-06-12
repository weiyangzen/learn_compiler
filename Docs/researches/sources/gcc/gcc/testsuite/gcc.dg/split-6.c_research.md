# Research: sources/gcc/gcc/testsuite/gcc.dg/split-6.c

## Purpose
This test is like split-3.c, but tests with a smaller stack frame, since that uses a different prologue. Exercises split-stack code generation or runtime support under deep recursion, context switching, or register-preservation stress.

## Important APIs/Data Structures
Defined functions: use_buffer, down, main. Headers pulled in: stdarg.h, stdlib.h.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes 2 conditional checks. Self-recursive structure is part of the scenario for down.

## Dependencies
Direct textual dependencies are stdarg.h, stdlib.h. Target or harness constraints are encoded through directives such as /* { dg-require-effective-target split_stack } */.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Split-stack failures are often ABI- or runtime-specific and can show up as silent corruption, crashes, or incorrect preserved registers.

## Test/Build Signals
dg-do expects `run`. Key options: `-fsplit-stack`. Target-support filters or skip/xfail rules are active for this case.
