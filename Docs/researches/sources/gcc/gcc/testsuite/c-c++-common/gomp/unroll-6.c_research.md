# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/unroll-6.c

## Purpose
This OpenMP loop transformation test covers `#pragma omp unroll` behavior in `unroll-6.c`, checking how GCC models unrolled iteration spaces, canonical loops, or expected diagnostics for the specific loop forms embedded in the file.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`, `main`.
- Pragmas/constructs: `#pragma omp unroll partial(8)`, `#pragma omp unroll partial(7)`.
- Preprocessor helpers: `ASSERT_EQ`, `ASSERT_EQ_PTR`.
- Global state/declarations that carry the test condition: `int iter = 0`, `int *i`.
- Compiler builtins visible in the source: `__builtin_abort`.

## Control Flow
The source is split across 8 functions (test1, test2, test3, test4, test5, test6...), each modeling a separate test case or helper path. Control flow is driven by OpenMP pragmas such as `omp unroll partial(8)` and 1 additional pragma forms, with loops serving as syntax/semantic carriers for the transformation under test. It contains 7 `for` loop(s), which GCC must parse, canonicalize, or instrument exactly as the inline directives expect. Conditional branches appear 2 time(s), typically to steer into the bug-triggering path or to create a specific tail-call, sanitizer, or optimizer-visible shape. The test uses 7 explicit `return` statement(s), often as the final observable behavior checked by codegen or diagnostics. Runtime validation funnels mismatches into `__builtin_abort`, making the control-flow endpoint a binary pass/fail signal.

## Dependencies
- Direct includes: `<stdio.h>`.
- Compilation flags pinned by the test: `-O0 -fopenmp-simd`.
- The key dependency is GCC OpenMP front-end support for the pragma forms embedded in the file; most tests do not need a full OpenMP runtime because compilation semantics are the primary signal.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.

## Risks
- OpenMP transformation tests can become stale if canonical-loop rules, pragma grammar, or lowering diagnostics evolve without updating the expected inline messages.
- Where the test self-checks with `__builtin_abort`, any missed corner case usually appears only as a generic abort, so triage depends on reproducing the exact compiled configuration.

## Test/Build Signals
- Primary harness action: `run`.
- Pinned build flags: `-O0 -fopenmp-simd`.
