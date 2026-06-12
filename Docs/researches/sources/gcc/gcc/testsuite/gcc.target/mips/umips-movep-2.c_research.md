# Research: sources/gcc/gcc/testsuite/gcc.target/mips/umips-movep-2.c

## Purpose
Check that we can generate the MOVEP instruction. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Top-level functions: `foo`.

## Control flow
Top-level flow is split across 1 small function(s): `foo`. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Backend configuration is primarily supplied by `-fpeephole2 -mgp32 (-mmicromips)`. Target-mode helper macros visible in the source: `MICROMIPS`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-fpeephole2 -mgp32 (-mmicromips)`.
- Skip conditions: code quality test.
- Post-compile validation uses `assembler` x1. Representative patterns include `movep`.
