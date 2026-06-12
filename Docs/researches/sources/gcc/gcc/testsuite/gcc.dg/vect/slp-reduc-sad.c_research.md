# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/slp-reduc-sad.c

## Purpose
Acts as an executable loop-aware SLP reduction test regression. The file prepares inputs, runs one or more loop kernels, and aborts if the scalar results diverge from the expected values. It validates loop-aware SLP handling of parallel accumulators or reductions while preserving the required fold order and semantics.

## Important APIs/Data Structures
- Named functions in the file are `foo`, `main`
- Key file-scope state includes `/* { dg-require-effective-target vect_usad_char } */ typedef unsigned short uint16_t;`; `typedef unsigned char uint8_t;`.

## Control Flow
- The file contains 2 explicit loop construct(s). A common pattern is setup, one or more target loops that expose SLP candidates, and a final scalar verification loop guarded by `#pragma GCC novector` in executable tests.
- Executable variants call `check_vect()` before running the kernel so unsupported machines silently skip the testcase instead of faulting on vector instructions.
- Verification failures terminate through `abort()` or `__builtin_abort()`, making any scalar mismatch or unexpected checksum a hard test failure.

## Dependencies
- Direct includes are `"tree-vect.h"`.
- Target gating depends on `dg-require-effective-target vect_usad_char`

## Integration Points
- The file integrates with the generic vector test harness through `tree-vect.h`, typically by calling `check_vect()` before touching the kernel and by reusing `VECTOR_BITS` in size calculations when variable-length vectors matter.
- Its main testsuite contract is with GCC vectorizer dumps: the `dg-final` directives check loop counts, SLP pack formation, permutation nodes, or lane-load/store markers after compilation.
- Executable variants also integrate a scalar oracle directly in `main` or a helper like `main1`, so runtime behavior and compile-time dump behavior are both part of the contract.

## Risks
- The biggest risk is brittleness of dump-based assertions: diagnostics, loop counts, or helper opcodes may change when GCC learns a new but still-correct vectorization strategy.

## Test/Build Signals
- The absence of `dg-do compile` means DejaGnu uses the default executable test flow for this source.
- Primary success signals come from `dg-final` dump checks such as `dg-final { scan-tree-dump "vect_recog_sad_pattern: detected" "vect" }`; `dg-final { scan-tree-dump "vectorizing stmts using SLP" "vect" }`; `dg-final { scan-tree-dump-times "vectorized 1 loops" 1 "vect" }`
- Runtime-capable tests call `check_vect()` first, so a host without the required SIMD support exits early and is treated as skipped rather than failed.
- The file also contains a scalar correctness signal: explicit `abort()` checks, `memcmp` against a reference array, or TSVC checksum validation through `run()`.
