# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/complex/vect-complex-operations-run.c

## Purpose
This file is a GCC testsuite input for runtime validation for complex vector kernels. It is exercised in `run-like harness source` mode and uses DejaGnu checks to prove compiler behavior through directive-based expectations. It defines 1 named function(s), with source shape tuned to expose a single vectorizer, lowering, or cost-model decision rather than general application logic.

## Important APIs/data structures
- Defined entrypoints: `main`.
- Data-shaping items visible in the file: macros `PREF, TYPE, TYPE2, EP, xstr, str, FCMP, CMP, and 1 more`, typedefs `none`, structs `none`.
- Compiler/runtime-facing symbols referenced directly: externs `none`, builtins `__builtin_abort`, notable calls `none`.
- Included headers or templates: `<stdio.h>, <complex.h>, <string.h>, <float.h>, <math.h>, "complex-operations.c"`.

## Control flow
- The source contains `1` function definition(s), `0` explicit loop(s), `1` conditional(s), and `3` pragma line(s), which is typical for a tightly-scoped vectorizer testcase.
- Most observable behavior is compile-time rather than runtime: the source shape, attributes, and statement ordering are written to steer a specific optimization pass and then inspected through dumps or assembly scans.

## Dependencies
- Direct source dependencies named in the file: `<stdio.h>, <complex.h>, <string.h>, <float.h>, <math.h>, "complex-operations.c"`.
- Target or feature gates: `vect_complex_add_double`. Build-option controls: `arm_v8_3a_complex_neon`.
- Complex-number variants also depend on the target exposing the requested complex arithmetic lowering, often under `-ffast-math`, `-fno-tree-loop-vectorize`, or Arm complex Neon option bundles.

## Integration points
- The file integrates with DejaGnu through `0` final scan directive(s), `0` warning directive(s), `0` error directive(s), and `0` message directive(s).
- Compiler-pass integration points are explicit: `0` tree-dump check(s), `0` assembler check(s), and `0` RTL/file check(s) are encoded in comments as acceptance criteria.

## Risks
- These tests are intentionally brittle with respect to optimizer wording and shape: changing statement order, line layout, or dump phrasing can break the expected scan strings without changing user-visible semantics.
- Floating-point and complex variants carry semantic-risk from fast-math assumptions, conjugation/rotation rewrites, and target-specific instruction selection differences.

## Test/build signals
- Harness mode: `default testsuite mode`. Effective-target gates: `vect_complex_add_double`.
- Explicit compiler-option signals: `arm_v8_3a_complex_neon`.
- Expectation summary encoded in comments: 0 tree, 0 assembler, 0 RTL/file scan directive(s); `dg-final` appears `0` time(s).

