# Research: sources/gcc/gcc/testsuite/gcc.target/mips/r10k-cache-barrier-8.c

## Purpose
Test that in-range stores to components of static objects do not get an unnecessary cache barrier. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Top-level functions: `foo`.

## Control flow
Top-level flow is split across 1 small function(s): `foo`. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Backend configuration is primarily supplied by `-mr10k-cache-barrier=store -G8`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-mr10k-cache-barrier=store -G8`.
- Post-compile validation uses `assembler-not` x1. Representative patterns include `cache`.
