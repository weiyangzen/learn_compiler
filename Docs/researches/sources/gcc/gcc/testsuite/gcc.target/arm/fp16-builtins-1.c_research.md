# Research: sources/gcc/gcc/testsuite/gcc.target/arm/fp16-builtins-1.c

## Purpose
This file acts as a runtime regression or behavior check.

## Important APIs/Data Structures
Direct includes: <stdlib.h>, <math.h>.
Defined functions/symbol entry points: set1, set2.
Externally referenced calls or builtin-like entry points: test1, p, abort, test2, main, __builtin_isnormal.
Macro surface used by the test: test1, test2.
Compiler/runtime builtins or ABI hooks touched here: __builtin_isfinite, __builtin_isinf, __builtin_isnan, __builtin_isnormal, __builtin_isgreater, __builtin_isgreaterequal, __builtin_isless, __builtin_islessequal, __builtin_islessgreater, __builtin_isunordered.
Notable target-specific mechanisms: abort-based failure path, half-precision storage/type.

## Control Flow
Primary control flow is split across: `set1`, `set2`.
Conditional branches are explicit in the source, often to encourage a specific conditional instruction sequence, compare folding, or IT-block layout.
Runtime variants use `abort` as the failure sink; success is silent and returns normally from `main` or the checked helper.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-options` x1.
Source-level dependencies are limited to the direct includes listed above; several wrappers rely on shared `.x` fragments or local helper files for the actual test body.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Runtime coverage is narrow and usually asserts only representative values or simple invariants; regressions outside those cases may go unnoticed.

## Test/Build Signals
Primary harness action: `dg-do run`.
Build knobs are encoded directly in the source via: `dg-options "-mfp16-format=ieee -std=gnu99"`.
