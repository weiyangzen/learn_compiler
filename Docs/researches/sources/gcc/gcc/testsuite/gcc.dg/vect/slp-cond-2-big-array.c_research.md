# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/slp-cond-2-big-array.c

## Purpose
Acts as an executable conditional SLP vectorization test regression. The file prepares inputs, runs one or more loop kernels, and aborts if the scalar results diverge from the expected values. It focuses on conditional expressions lowered into lane-wise selects or masked operations inside an SLP pack.

## Important APIs/Data Structures
- Named functions in the file are `f1`, `f2`, `f3`, `f4`, `main`
- Key file-scope state includes `/* { dg-require-effective-target vect_cond_mixed } */ /* { dg-require-effective-target vect_float } */ int d[N], e[N], f[N];`; `unsigned char k[N];`; `float a[N], b[N];`.
- Important compile-time parameters include `#define N 128`.

## Control Flow
- The file contains 8 explicit loop construct(s). A common pattern is setup, one or more target loops that expose SLP candidates, and a final scalar verification loop guarded by `#pragma GCC novector` in executable tests.
- Executable variants call `check_vect()` before running the kernel so unsupported machines silently skip the testcase instead of faulting on vector instructions.
- Verification failures terminate through `abort()` or `__builtin_abort()`, making any scalar mismatch or unexpected checksum a hard test failure.

## Dependencies
- Direct includes are `"tree-vect.h"`.
- Target gating depends on `dg-require-effective-target vect_cond_mixed`; `dg-require-effective-target vect_float`

## Integration Points
- The file integrates with the generic vector test harness through `tree-vect.h`, typically by calling `check_vect()` before touching the kernel and by reusing `VECTOR_BITS` in size calculations when variable-length vectors matter.
- Its main testsuite contract is with GCC vectorizer dumps: the `dg-final` directives check loop counts, SLP pack formation, permutation nodes, or lane-load/store markers after compilation.
- Executable variants also integrate a scalar oracle directly in `main` or a helper like `main1`, so runtime behavior and compile-time dump behavior are both part of the contract.

## Risks
- The biggest risk is brittleness of dump-based assertions: diagnostics, loop counts, or helper opcodes may change when GCC learns a new but still-correct vectorization strategy.

## Test/Build Signals
- The absence of `dg-do compile` means DejaGnu uses the default executable test flow for this source.
- Primary success signals come from `dg-final` dump checks such as `dg-final { scan-tree-dump-times "vectorizing stmts using SLP" 4 "vect" }`
- Runtime-capable tests call `check_vect()` first, so a host without the required SIMD support exits early and is treated as skipped rather than failed.
- The file also contains a scalar correctness signal: explicit `abort()` checks, `memcmp` against a reference array, or TSVC checksum validation through `run()`.
