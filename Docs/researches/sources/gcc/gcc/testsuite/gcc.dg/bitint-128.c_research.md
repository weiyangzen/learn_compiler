# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-128.c

## Purpose
Regression test for a union overlay between a vector float object and an optional `_BitInt(256)` scalar, with mutations through both views.

## Important APIs/Data Structures
Vector typedef `V`, union `u` containing `V v` and optional `_BitInt(256) b`, function `foo(int c)` mutating `u.v` and then `u.b`, and trivial `main` calling `foo(2)`.

## Control Flow
`foo` subtracts either `0.f` or `1.f` from every vector lane via `u.v`, then multiplies the overlaid `_BitInt` view by `c` when the width is available.

## Dependencies
Requires `-O2` and `_BitInt` support at least up to 256 for the scalar path.

## Integration Points
Exercises union aliasing, vector/scalar overlap, and optimized updates across different machine modes sharing storage.

## Risks
Cross-mode union accesses are optimizer-sensitive. A bug could incorrectly treat the second write as independent of the first or mishandle the shared storage representation.

## Test/Build Signals
Compile-only signal. The trivial `main` simply forces code generation.
