# Research: sources/gcc/gcc/testsuite/gcc.dg/sibcall-6.c

## Purpose
A simple check to see whether indirect calls are being sibcall optimized on targets that do support this notion, i.e. have the according call patterns in place.  Copyright (C) 2002 Free Software Foundation Inc. Contributed by Andreas Bauer <baueran@in.tum.de>. Verifies sibling-call and tail-call optimization while also checking that stack-frame reuse remains semantically correct.

## Important APIs/Data Structures
Defined functions: main. Key compiler/runtime entry points include __builtin_return_address. Relevant file-scope state includes int *f_addr; int b; int f.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes 1 conditional checks.

## Dependencies
Target or harness constraints are encoded through directives such as /* { dg-skip-if "" { { i?86-*-* x86_64-*-* } && { ia32 && { ! nonpic } } } } */.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Tail-call regressions can preserve return values while still breaking stack-frame reuse or call/return conventions.

## Test/Build Signals
dg-do expects `run`. Key options: `-Wno-old-style-definition -O2 -foptimize-sibling-calls -fno-ipa-cp`. Target-support filters or skip/xfail rules are active for this case.
