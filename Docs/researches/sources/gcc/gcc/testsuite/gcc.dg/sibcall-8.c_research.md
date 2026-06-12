# Research: sources/gcc/gcc/testsuite/gcc.dg/sibcall-8.c

## Purpose
Verifies sibling-call and tail-call optimization while also checking that stack-frame reuse remains semantically correct.

## Important APIs/Data Structures
Defined functions: func2, func1, main. Relevant file-scope state includes int result = 0.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Tail-call regressions can preserve return values while still breaking stack-frame reuse or call/return conventions.

## Test/Build Signals
dg-do expects `run`. Key options: `-O2 -foptimize-sibling-calls`.
