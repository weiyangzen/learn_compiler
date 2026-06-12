# Research: sources/gcc/gcc/testsuite/gcc.target/mips/octeon-exts-6.c

## Purpose
Cavium Octeon-specific code-generation test that steers GCC toward, or away from, the specialized instructions relevant to octeon-exts-6.c.

## Important APIs/data structures
Preprocessor helpers: `TEST_CHAR`, `TEST_SHORT`, `TEST`.

## Control flow
There is no substantial runtime control flow; the test is driven by declarations, initializers, or diagnostics that are validated after compilation.

## Dependencies
Backend configuration is primarily supplied by `-march=octeon -mgp64`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-march=octeon -mgp64`.
- Skip conditions: code quality test.
- Post-compile validation uses `assembler-not` x2; `assembler-times` x1. Representative patterns include `exts`, `dsll`, `sll`.
