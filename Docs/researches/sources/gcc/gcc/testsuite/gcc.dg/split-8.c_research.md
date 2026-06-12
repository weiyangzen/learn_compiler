# Research: sources/gcc/gcc/testsuite/gcc.dg/split-8.c

## Purpose
Testcase for PR86213. On the first call to __morestack there is a live value in xmm0, which was being clobbered by a call to getenv(). Exercises split-stack code generation or runtime support under deep recursion, context switching, or register-preservation stress.

## Important APIs/Data Structures
Defined functions: bar, foo, ck, main. Headers pulled in: stdlib.h. Relevant file-scope state includes double gd[8]; int z; typedef double (*fp)(double); fp g = foo.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes loop constructs (1 for) and 1 conditional checks.

## Dependencies
Direct textual dependencies are stdlib.h. Target or harness constraints are encoded through directives such as /* { dg-require-effective-target split_stack } */.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Split-stack failures are often ABI- or runtime-specific and can show up as silent corruption, crashes, or incorrect preserved registers.

## Test/Build Signals
dg-do expects `run`. Key options: `-fsplit-stack`. Target-support filters or skip/xfail rules are active for this case.
