# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/slp-perm-6.c

## Purpose
Acts as an executable lane permutation and load/store-lanes SLP test regression. The file prepares inputs, runs one or more loop kernels, and aborts if the scalar results diverge from the expected values. It stresses regrouping of scalar lanes into vector permutations, including load/store-lanes cases on capable targets.

## Important APIs/Data Structures
- Named functions in the file are `foo`, `main`
- Important compile-time parameters include `#define M00 100`, `#define M10 216`, `#define M20 23`, `#define M01 1322`, `#define M11 13`, plus other local constants..

## Control Flow
- The file contains 4 explicit loop construct(s). A common pattern is setup, one or more target loops that expose SLP candidates, and a final scalar verification loop guarded by `#pragma GCC novector` in executable tests.
- Executable variants call `check_vect()` before running the kernel so unsupported machines silently skip the testcase instead of faulting on vector instructions.
- Verification failures terminate through `abort()` or `__builtin_abort()`, making any scalar mismatch or unexpected checksum a hard test failure.

## Dependencies
- Direct includes are `<stdarg.h>`, `"tree-vect.h"`.
- Target gating depends on `dg-require-effective-target vect_int`

## Integration Points
- The file integrates with the generic vector test harness through `tree-vect.h`, typically by calling `check_vect()` before touching the kernel and by reusing `VECTOR_BITS` in size calculations when variable-length vectors matter.
- Its main testsuite contract is with GCC vectorizer dumps: the `dg-final` directives check loop counts, SLP pack formation, permutation nodes, or lane-load/store markers after compilation.
- Executable variants also integrate a scalar oracle directly in `main` or a helper like `main1`, so runtime behavior and compile-time dump behavior are both part of the contract.

## Risks
- The file already records expected-failure cases in its directives, which signals deliberate variation across targets, vector lengths, or alignment models and makes exact dump strings fragile.
- Vector-length-sensitive sizing or predicates make this testcase brittle across fixed-length and variable-length back ends; a valid optimization change can alter the observed loop or pack counts.

## Test/Build Signals
- The absence of `dg-do compile` means DejaGnu uses the default executable test flow for this source.
- Primary success signals come from `dg-final` dump checks such as `dg-final { scan-tree-dump-times "vectorized 1 loops" 1 "vect" { target vect_perm } }`; `dg-final { scan-tree-dump-times "vectorizing stmts using SLP" 2 "vect" { target vect_perm3_int } }`; `dg-final { scan-tree-dump "Built SLP cancelled: can use load/store-lanes" "vect" { target { vect_perm3_int && vect_load_lanes } xfail *-*-* } }`; `dg-final { scan-tree-dump "LOAD_LANES" "vect" { target vect_load_lanes } }`; `dg-final { scan-tree-dump "STORE_LANES" "vect" { target vect_load_lanes } }`
- Runtime-capable tests call `check_vect()` first, so a host without the required SIMD support exits early and is treated as skipped rather than failed.
- The file also contains a scalar correctness signal: explicit `abort()` checks, `memcmp` against a reference array, or TSVC checksum validation through `run()`.
