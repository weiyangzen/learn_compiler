# Research: sources/gcc/gcc/testsuite/gcc.dg/sibcall-2.c

## Purpose
Simple check that sibling calls are performed from a void non-leaf-function taking no arguments calling itself.  Copyright (C) 2002 Free Software Foundation Inc. Contributed by Hans-Peter Nilsson  <hp@bitrange.com>. Verifies sibling-call and tail-call optimization while also checking that stack-frame reuse remains semantically correct.

## Important APIs/Data Structures
Defined functions: main, recurser_void, track. Relevant file-scope state includes int n = 0; void *trackpoint.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes 4 conditional checks. Self-recursive structure is part of the scenario for recurser_void.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Tail-call regressions can preserve return values while still breaking stack-frame reuse or call/return conventions.

## Test/Build Signals
dg-do expects `run`. Key options: `-O2 -foptimize-sibling-calls`.
