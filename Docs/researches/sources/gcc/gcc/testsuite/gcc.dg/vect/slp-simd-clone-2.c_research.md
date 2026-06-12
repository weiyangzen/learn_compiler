# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/slp-simd-clone-2.c

## Purpose
Acts as an executable OpenMP SIMD clone vectorization test regression. The file prepares inputs, runs one or more loop kernels, and aborts if the scalar results diverge from the expected values. It checks that OpenMP SIMD clone generation still allows the caller loop to be vectorized with straight-line packs.

## Important APIs/Data Structures
- Named functions in the file are `foo`, `bar`, `main`
- Key file-scope state includes `/* { dg-require-effective-target vect_simd_clones } */ /* { dg-additional-options "-fopenmp-simd" } */ /* { dg-additional-options "-mavx2" { target avx2_runtime } } */ int x[1024];`.

## Control Flow
- The file contains 3 explicit loop construct(s). A common pattern is setup, one or more target loops that expose SLP candidates, and a final scalar verification loop guarded by `#pragma GCC novector` in executable tests.
- Executable variants call `check_vect()` before running the kernel so unsupported machines silently skip the testcase instead of faulting on vector instructions.
- Verification failures terminate through `abort()` or `__builtin_abort()`, making any scalar mismatch or unexpected checksum a hard test failure.

## Dependencies
- Direct includes are `"tree-vect.h"`.
- Target gating depends on `dg-require-effective-target vect_simd_clones`
- The testcase also relies on explicit compiler flags or add-options directives such as `dg-additional-options "-fopenmp-simd"`; `dg-additional-options "-mavx2" { target avx2_runtime }`.

## Integration Points
- The file integrates with the generic vector test harness through `tree-vect.h`, typically by calling `check_vect()` before touching the kernel and by reusing `VECTOR_BITS` in size calculations when variable-length vectors matter.
- Its main testsuite contract is with GCC vectorizer dumps: the `dg-final` directives check loop counts, SLP pack formation, permutation nodes, or lane-load/store markers after compilation.
- Executable variants also integrate a scalar oracle directly in `main` or a helper like `main1`, so runtime behavior and compile-time dump behavior are both part of the contract.

## Risks
- The biggest risk is brittleness of dump-based assertions: diagnostics, loop counts, or helper opcodes may change when GCC learns a new but still-correct vectorization strategy.

## Test/Build Signals
- The absence of `dg-do compile` means DejaGnu uses the default executable test flow for this source.
- Primary success signals come from `dg-final` dump checks such as `dg-final { scan-tree-dump "vectorizing stmts using SLP" "vect" { target avx2_runtime } }`
- Runtime-capable tests call `check_vect()` first, so a host without the required SIMD support exits early and is treated as skipped rather than failed.
- The file also contains a scalar correctness signal: explicit `abort()` checks, `memcmp` against a reference array, or TSVC checksum validation through `run()`.
