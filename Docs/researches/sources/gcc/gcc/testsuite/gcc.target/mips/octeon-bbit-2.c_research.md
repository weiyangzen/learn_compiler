# Research: sources/gcc/gcc/testsuite/gcc.target/mips/octeon-bbit-2.c

## Purpose
Cavium Octeon-specific code-generation test that steers GCC toward, or away from, the specialized instructions relevant to octeon-bbit-2.c.

## Important APIs/data structures
Top-level functions: `f`, `g`.
Builtins or target intrinsics: `__builtin_expect`.

## Control flow
Top-level flow is split across 2 small function(s): `f`, `g`. Looping appears in `f`, `g`, usually to make the backend emit repeated load/store or hazard-handling sequences. Conditional flow appears in `f`, `g`, which is how the test forces compare, branch, bit-test, or fused arithmetic patterns. Builtin-driven behavior is exercised through `__builtin_expect`, so control flow is secondary to the required instruction mapping.

## Dependencies
Backend configuration is primarily supplied by `-march=octeon -mbranch-likely -fno-unroll-loops`. Compiler builtins under test: `__builtin_expect`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-march=octeon -mbranch-likely -fno-unroll-loops`.
- Skip conditions: code quality test.
- Post-compile validation uses `assembler` x2; `assembler-not` x1. Representative patterns include `bbit`, `bnel`.
