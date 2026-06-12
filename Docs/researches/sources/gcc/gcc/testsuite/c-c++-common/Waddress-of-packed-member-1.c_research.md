# Research: sources/gcc/gcc/testsuite/c-c++-common/Waddress-of-packed-member-1.c

## Purpose
This test validates `-Waddress-of-packed-member` by distinguishing safe pointer uses from cases where taking the address of packed fields or arrays may produce unaligned pointer values.

## Important APIs/data structures
- `struct t` is marked `__attribute__((packed))` and contains scalars, pointers, arrays, and a `_Complex float`.
- Globals `t0`, `t10`, `t100`, `t1`, `t2`, `i1`, `i2`, `f0`, `f1`, and `u1` provide varied lvalue contexts.
- `foo()` enumerates many assignments annotated with either `dg-bogus` or `dg-warning`, some conditioned on `{ ! default_packed }`.

## Control flow
`foo()` performs a sequence of assignments and comma expressions. The file does not care about runtime values; it cares about whether GCC diagnoses expressions that fabricate pointers to potentially misaligned packed members like `&t0.b`, `t0.d`, or `&__real__ t0.f`, while staying quiet on cases that merely move already-stored pointers or convert whole-object addresses.

## Dependencies
The test depends on GCC's packed-layout analysis, target property `default_packed`, and DejaGnu directive handling. It uses no headers or libraries.

## Integration points
This file sits at the intersection of layout attributes, aliasing/pointer reasoning, and diagnostics. It exercises not just direct address-of expressions but also casts, dereference/address cancellation, comma expressions, and complex-number component access.

## Risks
Packed-member diagnostics are target-sensitive because some targets treat packed layout as naturally aligned. The large variety of equivalent expressions also makes it easy for frontend simplification changes to accidentally suppress or duplicate warnings.

## Test/build signals
Compilation passes only if warnings appear on the annotated potentially unaligned pointer constructions and remain absent on the `dg-bogus` cases, with target-specific gating for `default_packed`.
