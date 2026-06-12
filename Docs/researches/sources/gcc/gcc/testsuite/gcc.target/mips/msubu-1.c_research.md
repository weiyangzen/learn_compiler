# Research: sources/gcc/gcc/testsuite/gcc.target/mips/msubu-1.c

## Purpose
This test requires widening_mul. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Top-level functions: `f1`, `f2`.
Key typedefs: `ui`, `ull`.

## Control flow
Top-level flow is split across 2 small function(s): `f1`, `f2`. Conditional flow appears in `f2`, which is how the test forces compare, branch, bit-test, or fused arithmetic patterns.

## Dependencies
Backend configuration is primarily supplied by `-march=vr5400 -mgp32 -fexpensive-optimizations`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-march=vr5400 -mgp32 -fexpensive-optimizations`.
- Skip conditions: code quality test.
- Post-compile validation uses `assembler-times` x1. Representative patterns include `msacu`.
