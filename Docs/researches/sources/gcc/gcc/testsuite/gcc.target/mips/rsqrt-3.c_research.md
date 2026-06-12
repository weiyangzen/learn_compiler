# Research: sources/gcc/gcc/testsuite/gcc.target/mips/rsqrt-3.c

## Purpose
Targeted MIPS backend test for rsqrt-3.c, using a small source snippet to verify instruction selection, ABI behavior, or a previously reported regression.

## Important APIs/data structures
Top-level functions: `foo`, `bar`, `foof`, `barf`.

## Control flow
Top-level flow is split across 4 small function(s): `foo`, `bar`, `foof`, `barf`. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Backend configuration is primarily supplied by `isa=4 -mhard-float`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `isa=4 -mhard-float`.
- Skip conditions: code quality test.
- Post-compile validation uses `assembler-not` x2. Representative patterns include `rsqrt.d`, `rsqrt.s`.
