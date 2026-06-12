# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/slp-28.c

## Purpose
Acts as an executable straight-line program vectorization test regression. The file prepares inputs, runs one or more loop kernels, and aborts if the scalar results diverge from the expected values. It exercises one or more straight-line statement groups inside a counted loop and checks the expected SLP dump markers.

## Important APIs/Data Structures
- Named functions in the file are `main1`, `main`
- Key file-scope state includes `/* { dg-require-effective-target vect_int } */ /* { dg-additional-options "--param vect-epilogues-nomask=0" } */ unsigned short in[N] = {};`; `unsigned short in2[N] = {};`; `unsigned short in3[N] = {};`.
- Important compile-time parameters include `#define N (VECTOR_BITS * 4 / 16)`, `#define N 32`.

## Control Flow
- The file contains 7 explicit loop construct(s). A common pattern is setup, one or more target loops that expose SLP candidates, and a final scalar verification loop guarded by `#pragma GCC novector` in executable tests.
- Executable variants call `check_vect()` before running the kernel so unsupported machines silently skip the testcase instead of faulting on vector instructions.
- Verification failures terminate through `abort()` or `__builtin_abort()`, making any scalar mismatch or unexpected checksum a hard test failure.

## Dependencies
- Direct includes are `<stdarg.h>`, `"tree-vect.h"`.
- Target gating depends on `dg-require-effective-target vect_int`
- The testcase also relies on explicit compiler flags or add-options directives such as `dg-additional-options "--param vect-epilogues-nomask=0"`.

## Integration Points
- The file integrates with the generic vector test harness through `tree-vect.h`, typically by calling `check_vect()` before touching the kernel and by reusing `VECTOR_BITS` in size calculations when variable-length vectors matter.
- Its main testsuite contract is with GCC vectorizer dumps: the `dg-final` directives check loop counts, SLP pack formation, permutation nodes, or lane-load/store markers after compilation.
- Executable variants also integrate a scalar oracle directly in `main` or a helper like `main1`, so runtime behavior and compile-time dump behavior are both part of the contract.

## Risks
- Vector-length-sensitive sizing or predicates make this testcase brittle across fixed-length and variable-length back ends; a valid optimization change can alter the observed loop or pack counts.

## Test/Build Signals
- The absence of `dg-do compile` means DejaGnu uses the default executable test flow for this source.
- Primary success signals come from `dg-final` dump checks such as `dg-final { scan-tree-dump-times "vectorized 2 loops" 1 "vect" }`; `dg-final { scan-tree-dump-times "vectorizing stmts using SLP" 2 "vect" }`
- Runtime-capable tests call `check_vect()` first, so a host without the required SIMD support exits early and is treated as skipped rather than failed.
- The file also contains a scalar correctness signal: explicit `abort()` checks, `memcmp` against a reference array, or TSVC checksum validation through `run()`.
