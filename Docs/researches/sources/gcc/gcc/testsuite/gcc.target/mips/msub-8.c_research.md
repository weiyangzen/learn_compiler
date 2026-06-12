# Research: sources/gcc/gcc/testsuite/gcc.target/mips/msub-8.c

## Purpose
Arithmetic code-quality test that checks how GCC lowers multiply or multiply-accumulate expressions in msub-8.c.

## Important APIs/data structures
Top-level functions: `f2`.

## Control flow
Top-level flow is split across 1 small function(s): `f2`. Volatile accesses in `f2` suppress unwanted optimization and keep memory ordering visible in assembly.

## Dependencies
Backend configuration is primarily supplied by `-march=5kc`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set. Execution- or volatility-sensitive tests rely on precise lowering; aggressive optimization or ABI changes can alter the observable pattern even when semantics stay correct.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-march=5kc`.
- Skip conditions: code quality test.
- Post-compile validation uses `assembler` x1; `assembler-not` x3. Representative patterns include `mul`, `msub`, `mtlo`, `mflo`.
