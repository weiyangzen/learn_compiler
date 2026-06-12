# Research: sources/gcc/gcc/testsuite/gcc.target/mips/msa-ds.c

## Purpose
Check that delay slots for MSA branches are filled. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Top-level functions: `__attribute__`.
Builtins or target intrinsics: `__builtin_msa_bnz_w`, `__builtin_msa_bz_w`.
Attributes that shape ABI or codegen: `cold`, `vector_size (16`.

## Control flow
Top-level flow is split across 1 small function(s): `__attribute__`. Conditional flow appears in `__attribute__`, which is how the test forces compare, branch, bit-test, or fused arithmetic patterns. Builtin-driven behavior is exercised through `__builtin_msa_bnz_w`, `__builtin_msa_bz_w`, so control flow is secondary to the required instruction mapping.

## Dependencies
Backend configuration is primarily supplied by `-mmsa -mfp64 -mhard-float`. Compiler builtins under test: `__builtin_msa_bnz_w`, `__builtin_msa_bz_w`. Source-level attributes steering lowering: `cold`, `vector_size (16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-mmsa -mfp64 -mhard-float`.
- Skip conditions: code quality test.
- Post-compile validation uses `assembler-not` x2. Representative patterns include `foo`, `bar`.
