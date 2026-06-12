# Research: sources/gcc/gcc/testsuite/gcc.dg/split-7.c

## Purpose
A case that used to fail on 32-bit x86 when optimizing and not using -maccumulate-args.  The stack adjustment of the alloca got mixed up with the arguments pushed on the stack to the function before the call of alloca. Exercises split-stack code generation or runtime support under deep recursion, context switching, or register-preservation stress.

## Important APIs/Data Structures
Defined functions: gobats, check_aligned, gap, main. Typedefs s. Headers pulled in: stdlib.h. Relevant file-scope state includes typedef struct { const char* s; int l; } s; typedef unsigned long long align16 __attribute__ ((aligned(16))).

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes 1 conditional checks.

## Dependencies
Direct textual dependencies are stdlib.h. Target or harness constraints are encoded through directives such as /* { dg-require-effective-target split_stack } */.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Split-stack failures are often ABI- or runtime-specific and can show up as silent corruption, crashes, or incorrect preserved registers.

## Test/Build Signals
dg-do expects `run`. Key options: `-fsplit-stack -O2`; `-fsplit-stack -O2 -mno-accumulate-outgoing-args`. Target-support filters or skip/xfail rules are active for this case.
