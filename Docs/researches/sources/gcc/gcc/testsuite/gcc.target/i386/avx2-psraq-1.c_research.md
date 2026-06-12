# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx2-psraq-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx2-psraq-1.c` is a runtime-oriented AVX2 GCC i386 regression or intrinsic test. It executes small helpers for psraq 1 under options such as `"-O2 -mavx2 -mno-avx512f"`.

## Important APIs/Data Structures
- Defined functions: `TEST`.
- Preprocessor macros: `CHECK_H`, `TEST`, `TESTN`, `TESTS`.
- Named data structures or aliases: `N`.
- GCC attributes that affect semantics or codegen: `vector_size (32`, `noipa`.

## Control Flow
The runtime path is shallow and deliberate: execution enters `TEST`, performs feature-gated setup, runs one or more straight-line helper routines, then compares results with scalar reference data or aborts on mismatch.

## Dependencies
Direct compile options: `"-O2 -mavx2 -mno-avx512f"`. Effective-target prerequisites: `avx2`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX2.

## Risks
Runtime cases depend on host feature probing and OS XSAVE support, so they can silently skip or fail for environment reasons unrelated to the targeted logic. Attribute-driven behavior can regress either in parsing or in backend honor of the attribute contract.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O2 -mavx2 -mno-avx512f"`.
- `dg-require-effective-target`: `avx2`.
- No embedded `dg-final` assertions; the signal is successful compile or run completion.
