# Research: sources/gcc/gcc/testsuite/gcc.target/mips/octeon-baddu-1.c

## Purpose
Cavium Octeon-specific code-generation test that steers GCC toward, or away from, the specialized instructions relevant to octeon-baddu-1.c.

## Important APIs/data structures
Top-level functions: `g`, `h`, `ff`, `gg`.

## Control flow
Top-level flow is split across 4 small function(s): `g`, `h`, `ff`, `gg`. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Backend configuration is primarily supplied by `-march=octeon`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-march=octeon`.
- Skip conditions: code quality test.
- Post-compile validation uses `assembler-not` x1; `assembler-times` x1. Representative patterns include `baddu`, `andi`.
