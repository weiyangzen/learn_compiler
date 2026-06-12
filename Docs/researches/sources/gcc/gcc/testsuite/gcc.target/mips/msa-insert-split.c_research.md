# Research: sources/gcc/gcc/testsuite/gcc.target/mips/msa-insert-split.c

## Purpose
MIPS SIMD Architecture (MSA) code-generation test that checks how GCC lowers vector operations in msa-insert-split.c under the requested ABI and ISA flags.

## Important APIs/data structures
Top-level functions: `foo`.
Attributes that shape ABI or codegen: `vector_size (16`.

## Control flow
Top-level flow is split across 1 small function(s): `foo`. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Backend configuration is primarily supplied by `-fno-tree-vectorize -mfp64 -mhard-float -mmsa`. Source-level attributes steering lowering: `vector_size (16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-fno-tree-vectorize -mfp64 -mhard-float -mmsa`.
- Skip conditions: code quality test.
- Post-compile validation uses `assembler-not` x1; `assembler-times` x1. Representative patterns include `insert.w`, `insve.d`.
