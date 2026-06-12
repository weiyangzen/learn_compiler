# Research: sources/gcc/gcc/testsuite/gcc.target/mips/msub-5.c

## Purpose
Arithmetic code-quality test that checks how GCC lowers multiply or multiply-accumulate expressions in msub-5.c.

## Important APIs/data structures
Top-level functions: `f1`, `f2`, `f3`.

## Control flow
Top-level flow is split across 3 small function(s): `f1`, `f2`, `f3`. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Backend configuration is primarily supplied by `-march=5kc`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-march=5kc`.
- Skip conditions: code quality test.
- Post-compile validation uses `assembler-not` x1; `assembler-times` x2. Representative patterns include `msub`, `mtlo`, `mflo`.
