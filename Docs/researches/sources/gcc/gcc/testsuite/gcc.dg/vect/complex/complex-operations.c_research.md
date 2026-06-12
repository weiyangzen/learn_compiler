# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/complex/complex-operations.c

## Purpose
This file is a GCC testsuite input for shared complex arithmetic kernel coverage. It is exercised in `compile-oriented harness source` mode and uses DejaGnu checks to prove compiler behavior through directive-based expectations. It is mostly declarative/template-oriented, with source shape tuned to expose a single vectorizer, lowering, or cost-model decision rather than general application logic.

## Important APIs/data structures
- Defined entrypoints: `none`.
- Data-shaping items visible in the file: macros `PREF, FX, MK, N, TYPE`, typedefs `none`, structs `none`.
- Compiler/runtime-facing symbols referenced directly: externs `none`, builtins `none`, notable calls `conj`.
- Included headers or templates: `<stdio.h>, <complex.h>`.

## Control flow
- The source contains `0` function definition(s), `44` explicit loop(s), `0` conditional(s), and `0` pragma line(s), which is typical for a tightly-scoped vectorizer testcase.
- Most observable behavior is compile-time rather than runtime: the source shape, attributes, and statement ordering are written to steer a specific optimization pass and then inspected through dumps or assembly scans.

## Dependencies
- Direct source dependencies named in the file: `<stdio.h>, <complex.h>`.
- Target or feature gates: `none`. Build-option controls: `none`.
- Complex-number variants also depend on the target exposing the requested complex arithmetic lowering, often under `-ffast-math`, `-fno-tree-loop-vectorize`, or Arm complex Neon option bundles.

## Integration points
- The file integrates with DejaGnu through `0` final scan directive(s), `0` warning directive(s), `0` error directive(s), and `0` message directive(s).
- Compiler-pass integration points are explicit: `0` tree-dump check(s), `0` assembler check(s), and `0` RTL/file check(s) are encoded in comments as acceptance criteria.

## Risks
- These tests are intentionally brittle with respect to optimizer wording and shape: changing statement order, line layout, or dump phrasing can break the expected scan strings without changing user-visible semantics.
- Floating-point and complex variants carry semantic-risk from fast-math assumptions, conjugation/rotation rewrites, and target-specific instruction selection differences.

## Test/build signals
- Harness mode: `default testsuite mode`. Effective-target gates: `none`.
- Explicit compiler-option signals: `none`.
- Expectation summary encoded in comments: 0 tree, 0 assembler, 0 RTL/file scan directive(s); `dg-final` appears `0` time(s).

