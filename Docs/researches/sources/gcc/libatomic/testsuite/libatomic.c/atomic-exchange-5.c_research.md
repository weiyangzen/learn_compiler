# Research: sources/gcc/libatomic/testsuite/libatomic.c/atomic-exchange-5.c
## Purpose
- Verifies 16-byte exchange behavior for both the direct `_n` builtin and generic exchange API when `__int128_t` is available.

## Important APIs/Data Structures
- Uses `__int128_t` globals `v`, `count`, and `ret`.
- Guarded by `dg-require-effective-target int128`.

## Control Flow
- Performs the same old-value/new-value assertions as the smaller exchange tests for relaxed, acquire, release, acq_rel, and seq-cst orders.
- Repeats the checks with the generic exchange API.

## Dependencies
- Depends on 128-bit integer support and a valid 16-byte exchange implementation, whether native or lock-based.

## Integration Points
- Exercises the largest exact-width exchange path and can expose 16-byte fallback or alignment issues.

## Risks
- Limited target availability reduces routine coverage.

## Test/Build Signals
- Effective-target gating and successful execution are the main signals that 16-byte exchange support is intact.
