# Research: sources/gcc/gcc/testsuite/gcc.target/mips/r10k-cache-barrier-9.c

## Purpose
Test that out-of-range stores to components of static objects are protected by a cache barrier. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Top-level functions: `foo`.

## Control flow
Top-level flow is split across 1 small function(s): `foo`. Conditional flow appears in `foo`, which is how the test forces compare, branch, bit-test, or fused arithmetic patterns.

## Dependencies
Backend configuration is primarily supplied by `-mr10k-cache-barrier=store -G8 -w`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-mr10k-cache-barrier=store -G8 -w`.
- Post-compile validation uses `assembler-times` x1. Representative patterns include `cache`.
