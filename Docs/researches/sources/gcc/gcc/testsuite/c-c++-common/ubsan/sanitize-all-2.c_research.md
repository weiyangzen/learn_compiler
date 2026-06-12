# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/sanitize-all-2.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `sanitize-all` testcase family and is exercised as a run unit rather than as production library code. The top-of-file comments frame the case around `Test -f sanitize =all`.

## Important APIs/data structures
- Defined routines: f1, f2, f3, main.
- Declared routine surface: volatile.

## Control flow
Execution starts from f1, f2, f3, main when the harness compiles, runs, or imports this file. Visible control constructs include 3 if, 4 return.

## Dependencies
Forward or external APIs referenced in this file: volatile. Compiler builtins referenced directly: __builtin_calloc, __builtin_unreachable.

## Integration points
DejaGnu action: run. Primary harness options: -fsanitize=undefined,float-cast-overflow,float-divide-by-zero -fno-sanitize=all -fdump-tree-optimized. Skip gates: { *-*-*. The file uses 2 `dg-final` checks to integrate with dump scanning or post-run output validation. The test contract is encoded inline in `sanitize-all-2.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Optimization-sensitive expectations can move when folding, inlining, or late simplification changes the shape of the code under test. Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text. Direct builtin use couples the testcase to exact front-end lowering and builtin semantics rather than just source-level behavior.

## Test/build signals
Build/test signals visible in the file: 40 source lines, 1 dg-do markers, 1 dg-options markers, 2 dg-skip-if markers, 2 dg-final markers, 4 function bodies.
