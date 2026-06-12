# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/trapv-vect-reduc-4.c

## Purpose
Acts as a compile-only overflow-trapping reduction vectorization test regression. The source is meant to drive GCC into a specific vectorizer transformation or dump message without needing to run a binary. It validates loop-aware SLP handling of parallel accumulators or reductions while preserving the required fold order and semantics.

## Important APIs/Data Structures
- Named functions in the file are `main1`, `main`
- Important compile-time parameters include `#define N 16`, `#define DIFF 242`.

## Control Flow
- The file contains 3 explicit loop construct(s). A common pattern is setup, one or more target loops that expose SLP candidates, and a final scalar verification loop guarded by `#pragma GCC novector` in executable tests.
- Executable variants call `check_vect()` before running the kernel so unsupported machines silently skip the testcase instead of faulting on vector instructions.
- Verification failures terminate through `abort()` or `__builtin_abort()`, making any scalar mismatch or unexpected checksum a hard test failure.

## Dependencies
- Direct includes are `<stdarg.h>`, `"tree-vect.h"`.
- Target gating depends on `dg-require-effective-target vect_int`
- The testcase also relies on explicit compiler flags or add-options directives such as `dg-additional-options "-ftrapv --param vect-epilogues-nomask=0"`.

## Integration Points
- The file integrates with the generic vector test harness through `tree-vect.h`, typically by calling `check_vect()` before touching the kernel and by reusing `VECTOR_BITS` in size calculations when variable-length vectors matter.
- Its main testsuite contract is with GCC vectorizer dumps: the `dg-final` directives check loop counts, SLP pack formation, permutation nodes, or lane-load/store markers after compilation.
- Executable variants also integrate a scalar oracle directly in `main` or a helper like `main1`, so runtime behavior and compile-time dump behavior are both part of the contract.

## Risks
- The file already records expected-failure cases in its directives, which signals deliberate variation across targets, vector lengths, or alignment models and makes exact dump strings fragile.
- Vector-length-sensitive sizing or predicates make this testcase brittle across fixed-length and variable-length back ends; a valid optimization change can alter the observed loop or pack counts.
- Overflow trapping tightens semantics: reductions must preserve trapping behavior and effective order, so transformations that are safe for ordinary arithmetic may be wrong here.

## Test/Build Signals
- Mode is defined by `dg-do compile`.
- Primary success signals come from `dg-final` dump checks such as `dg-final { scan-tree-dump-times "Detected reduction\\." 3 "vect" { target { ! vect_multiple_sizes } xfail vect_variable_length } }`; `dg-final { scan-tree-dump "Detected reduction\\." "vect" { target vect_multiple_sizes } }`; `dg-final { scan-tree-dump-times "vectorized 3 loops" 1 "vect" { target { ! vect_no_int_min_max } } }`; `dg-final { scan-tree-dump-times {using an in-order \(fold-left\) reduction} 1 "vect" }`
- Runtime-capable tests call `check_vect()` first, so a host without the required SIMD support exits early and is treated as skipped rather than failed.
- The file also contains a scalar correctness signal: explicit `abort()` checks, `memcmp` against a reference array, or TSVC checksum validation through `run()`.
