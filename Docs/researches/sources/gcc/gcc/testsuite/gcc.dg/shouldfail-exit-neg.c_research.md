# Research: sources/gcc/gcc/testsuite/gcc.dg/shouldfail-exit-neg.c

## Purpose
Raise red flags if the way programs are meant to flag failures aren't detected as such.  This is unlikely to indicate a compiler problem, but maybe a runtime or test infrastructure problem. Validates the testsuite harness by confirming that an intentional runtime failure is classified as an expected failure.

## Important APIs/Data Structures
Defined functions: main. Key compiler/runtime entry points include __builtin_exit.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
If the harness misclassifies abnormal termination, unrelated compiler regressions can be hidden or the testsuite can flag false failures.

## Test/Build Signals
dg-do expects `run`.
