# Research: sources/gcc/gcc/testsuite/gcc.dg/sibcall-10.c

## Purpose
Simple check that sibling calls are performed from a void non-leaf-function taking no arguments calling a function which is about the same as itself.  Copyright (C) 2002 Free Software Foundation Inc. Contributed by Hans-Peter Nilsson  <hp@bitrange.com>. Verifies sibling-call and tail-call optimization while also checking that stack-frame reuse remains semantically correct.

## Important APIs/Data Structures
Defined functions: main, track. Relevant file-scope state includes static volatile int v; int n = 0; void *trackpoint.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes 7 conditional checks.

## Dependencies
Target or harness constraints are encoded through directives such as /* { dg-do run { xfail { { amdgcn*-*-* cris-*-* csky-*-* h8300-*-* hppa*64*-*-* m32r-*-* mcore-*-* mn10300-*-* msp430*-*-* nds32*-*-* xstormy16-*-* v850*-*-* vax-*-* xtensa*-*-* nvptx*-*-* } || { arm*-*-* && { ! arm32 } } } } } */; /* { dg-skip-if "" { powerpc*-*-* } { "-mlongcall" } { "" } } */; /* { dg-skip-if "" { riscv*-*-* } { "-msave-restore" } { "" } } */.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Tail-call regressions can preserve return values while still breaking stack-frame reuse or call/return conventions.

## Test/Build Signals
dg-do expects `run`. Key options: `-O2 -foptimize-sibling-calls`. Target-support filters or skip/xfail rules are active for this case.
