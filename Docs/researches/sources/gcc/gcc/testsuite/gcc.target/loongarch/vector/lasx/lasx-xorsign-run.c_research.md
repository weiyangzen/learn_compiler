# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xorsign-run.c

## Purpose
This runtime test validates the behavior of the vectorized xorsign transformation implemented in the companion source file. It checks actual numerical results on hardware that supports LoongArch ASX/LASX execution.

## Important APIs/Data Structures
- Includes `"lasx-xorsign.c"` to compile the tested kernels into the run test.
- Arrays `a`, `b`, `r` for float and `ad`, `bd`, `rd` for double hold inputs and outputs.
- `check_xorsignf()` and `check_xorsign()` compare results against scalar `__builtin_copysign[f]` reference expressions.
- `abort()` signals failure.

## Control Flow
1. `main()` calls `my_xorsignf` and `my_xorsign`.
2. Each checker loops over `N=16` elements.
3. If any output differs from `input * copysign(1, sign_source)`, the test aborts.
4. On success, `main()` returns `0`.
The checker functions are forced to `-O0` to keep the reference computation straightforward.

## Dependencies
- `dg-require-effective-target loongarch_asx_hw`.
- The included `lasx-xorsign.c` implementation.
- Runtime support for `abort`.

## Integration Points
- Validates that the compile-only optimization test has correct observable behavior.
- Couples vectorized lowering from the included implementation with scalar reference semantics in the same translation unit.

## Risks
- Uses exact `!=` comparison on fixed test data; that is acceptable here because the transformation is sign manipulation, not approximate arithmetic.
- Hardware gating means the test does not run on all test environments.

## Test/Build Signals
- `dg-do run` makes this one of the few execution-based files in the subset.
- Success signal is simply normal process exit; any mismatch aborts.
