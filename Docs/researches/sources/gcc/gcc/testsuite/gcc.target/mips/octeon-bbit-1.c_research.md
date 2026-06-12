# Research: sources/gcc/gcc/testsuite/gcc.target/mips/octeon-bbit-1.c

## Purpose
Cavium Octeon-specific code-generation test that steers GCC toward, or away from, the specialized instructions relevant to octeon-bbit-1.c.

## Important APIs/data structures
Top-level functions: `f1`, `f2`, `__attribute__`, `f4`, `f5`, `f6`, `f3`, `test_bit`.
Attributes that shape ABI or codegen: `always_inline`, `noipa`.

## Control flow
Top-level flow is split across 8 small function(s): `f1`, `f2`, `__attribute__`, `f4`, `f5`, `f6`, `f3`, `test_bit`. Conditional flow appears in `f1`, `f2`, `__attribute__`, `f4`, `f5`, `f6`, which is how the test forces compare, branch, bit-test, or fused arithmetic patterns.

## Dependencies
Backend configuration is primarily supplied by `-march=octeon`. Source-level attributes steering lowering: `always_inline`, `noipa`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-march=octeon`.
- Skip conditions: code quality test.
- Post-compile validation uses `assembler` x2; `assembler-not` x1; `assembler-times` x1. Representative patterns include `bbit1`, `bbit0`, `bbit`, `andi`.
