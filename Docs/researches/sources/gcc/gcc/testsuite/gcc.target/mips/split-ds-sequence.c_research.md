# Research: sources/gcc/gcc/testsuite/gcc.target/mips/split-ds-sequence.c

## Purpose
Targeted MIPS backend test for split-ds-sequence.c, using a small source snippet to verify instruction selection, ABI behavior, or a previously reported regression.

## Important APIs/data structures
Top-level functions: `testg2`.

## Control flow
Top-level flow is split across 1 small function(s): `testg2`. Looping appears in `testg2`, usually to make the backend emit repeated load/store or hazard-handling sequences.

## Dependencies
Backend configuration is primarily supplied by `isa_rev>=6`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `isa_rev>=6`.
- Skip conditions: code quality test.
- Post-compile validation uses `assembler-not` x1. Representative patterns include `nop`.
