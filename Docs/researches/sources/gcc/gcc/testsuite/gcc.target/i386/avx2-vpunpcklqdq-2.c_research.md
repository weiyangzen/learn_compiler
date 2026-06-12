# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx2-vpunpcklqdq-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx2-vpunpcklqdq-2.c` is a runtime-oriented AVX2 GCC i386 regression or intrinsic test. It executes small helpers for vpunpcklqdq 2 under options such as `"-O2 -mavx2"`.

## Important APIs/Data Structures
- Defined functions: `compute_punpcklqdq256`, `avx2_test`.
- Preprocessor macros: `N`.
- Builtins or intrinsics under test: `_mm256_unpacklo_epi64`.

## Control Flow
The runtime path is shallow and deliberate: execution enters `compute_punpcklqdq256`, performs feature-gated setup, runs one or more straight-line helper routines, then compares results with scalar reference data or aborts on mismatch.

## Dependencies
Included headers: `<string.h>`, `"avx2-check.h"`. Direct compile options: `"-O2 -mavx2"`. Effective-target prerequisites: `avx2`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX2. It also composes with local testsuite helpers such as `"avx2-check.h"`.

## Risks
Runtime cases depend on host feature probing and OS XSAVE support, so they can silently skip or fail for environment reasons unrelated to the targeted logic.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O2 -mavx2"`.
- `dg-require-effective-target`: `avx2`.
- No embedded `dg-final` assertions; the signal is successful compile or run completion.
