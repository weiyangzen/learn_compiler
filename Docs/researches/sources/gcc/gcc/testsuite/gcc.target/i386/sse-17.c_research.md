# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-17.c

## Purpose
This runtime SSE2 test validates `_mm_movehl_ps` lane movement and argument passing through union/vector conversions.

## Important APIs/Data Structures
The central union `u` overlays `__v4sf` and `float[4]`. Helpers `setupa`, `setupb`, `foo`, and `bar` are all `noinline` to preserve call boundaries. The key intrinsic is `_mm_movehl_ps`.

## Control Flow
`sse2_test` builds two vectors with known values, conditionally calls `bar` on a dead path to keep ABI edges present, then computes `b.v = _mm_movehl_ps(a.v, b.v)`. `foo` receives the original `a` and transformed `b` and aborts unless `b` now contains `{7.0, 8.0, 3.0, 4.0}` in its scalar view.

## Dependencies
It depends on `sse2-check.h`, `<xmmintrin.h>`, and runtime SSE2 support.

## Integration Points
This test covers both intrinsic semantics and how GCC moves vector values across function boundaries and union overlays.

## Risks
The lane ordering is easy to misread, so the expected float sequence is the real heart of the regression. The dead `if (untrue)` branch exists only to preserve a more realistic ABI environment.

## Test/Build Signals
Success is host-gated runtime completion with no abort from the lane-value check.
