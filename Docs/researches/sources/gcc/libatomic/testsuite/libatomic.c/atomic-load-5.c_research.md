# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-load-5.c
## Purpose
- Validates 16-byte load behavior when `__int128_t` is available.

## Important APIs/Data Structures
- Uses `__int128_t` globals `v` and `count`.
- Guarded by `dg-require-effective-target int128`.

## Control Flow
- Performs direct and generic loads under relaxed, acquire, consume, and seq-cst orders while checking that returned values match the incrementing test state.

## Dependencies
- Depends on 128-bit integer support and a functional 16-byte load implementation, native or emulated.

## Integration Points
- Exercises the largest exact-width load path exposed through libatomic.

## Risks
- Target coverage is narrower, so regressions can hide longer in this path.

## Test/Build Signals
- Effective-target gating plus successful execution are the main signals for 16-byte load support.
