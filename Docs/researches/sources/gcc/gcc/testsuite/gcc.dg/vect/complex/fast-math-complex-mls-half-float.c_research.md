# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/complex/fast-math-complex-mls-half-float.c

## Purpose
This file is a GCC testsuite input for fast-math complex vectorization coverage. It is exercised in `compile` mode and uses DejaGnu checks to prove compiler behavior through 3 tree-dump expectation(s). It is mostly declarative/template-oriented, with source shape tuned to expose a single vectorizer, lowering, or cost-model decision rather than general application logic. The opening non-directive comment frames it as: COMPLEX_ADD_ROT270 is no longer recognized in fms_elemconjsnd. The COMPLEX_EXPR that prevented reassoc from changing X - (Y + Z) into (X + (-Y)) + (-Z) has been removed since the introduction of DCE at the end of cplxlower1..

## Important APIs/data structures
- Defined entrypoints: `none`.
- Data-shaping items visible in the file: macros `TYPE, N`, typedefs `none`, structs `none`.
- Compiler/runtime-facing symbols referenced directly: externs `none`, builtins `none`, notable calls `none`.
- Included headers or templates: `"complex-mls-template.c"`.

## Control flow
- The source contains `0` function definition(s), `0` explicit loop(s), `0` conditional(s), and `0` pragma line(s), which is typical for a tightly-scoped vectorizer testcase.
- Most observable behavior is compile-time rather than runtime: the source shape, attributes, and statement ordering are written to steer a specific optimization pass and then inspected through dumps or assembly scans.
- The file also participates in include-time composition, using local `.c` templates as bodies whose loops or straight-line statements are specialized by preceding macro definitions.

## Dependencies
- Direct source dependencies named in the file: `"complex-mls-template.c"`.
- Target or feature gates: `vect_complex_add_half, arm_v8_3a_fp16_complex_neon_ok`. Build-option controls: `arm_v8_3a_fp16_complex_neon, -ffast-math`.
- Complex-number variants also depend on the target exposing the requested complex arithmetic lowering, often under `-ffast-math`, `-fno-tree-loop-vectorize`, or Arm complex Neon option bundles.

## Integration points
- The file integrates with DejaGnu through `3` final scan directive(s), `0` warning directive(s), `0` error directive(s), and `0` message directive(s).
- Compiler-pass integration points are explicit: `3` tree-dump check(s), `0` assembler check(s), and `0` RTL/file check(s) are encoded in comments as acceptance criteria.
- Template-driven files integrate by textual inclusion: wrapper sources set `TYPE`, `N`, `PREF`, `UNROLL`, or target options before including a common implementation body.

## Risks
- These tests are intentionally brittle with respect to optimizer wording and shape: changing statement order, line layout, or dump phrasing can break the expected scan strings without changing user-visible semantics.
- Floating-point and complex variants carry semantic-risk from fast-math assumptions, conjugation/rotation rewrites, and target-specific instruction selection differences.

## Test/build signals
- Harness mode: `compile`. Effective-target gates: `vect_complex_add_half, arm_v8_3a_fp16_complex_neon_ok`.
- Explicit compiler-option signals: `arm_v8_3a_fp16_complex_neon, -ffast-math`.
- Expectation summary encoded in comments: 3 tree, 0 assembler, 0 RTL/file scan directive(s); `dg-final` appears `3` time(s).

