# Research: sources/gcc/gcc/testsuite/gcc.target/mips/msa-dpadd-dpsub.c

## Purpose
MIPS SIMD Architecture (MSA) code-generation test that checks how GCC lowers vector operations in msa-dpadd-dpsub.c under the requested ABI and ISA flags.

## Important APIs/data structures
Top-level functions: `foo`.
Builtins or target intrinsics: `__builtin_msa_dpadd_s_w`, `__builtin_msa_dpsub_s_w`, `__builtin_msa_ld_w`, `__builtin_msa_st_w`.
Attributes that shape ABI or codegen: `vector_size (16`.

## Control flow
Top-level flow is split across 1 small function(s): `foo`. Builtin-driven behavior is exercised through `__builtin_msa_dpadd_s_w`, `__builtin_msa_dpsub_s_w`, `__builtin_msa_ld_w`, `__builtin_msa_st_w`, so control flow is secondary to the required instruction mapping.

## Dependencies
Backend configuration is primarily supplied by `-mfp64 -mhard-float -mmsa`. Compiler builtins under test: `__builtin_msa_dpadd_s_w`, `__builtin_msa_dpsub_s_w`, `__builtin_msa_ld_w`, `__builtin_msa_st_w`. Source-level attributes steering lowering: `vector_size (16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-mfp64 -mhard-float -mmsa`.
- Skip conditions: code quality test.
- Post-compile validation uses `assembler-not` x1. Representative patterns include `move.v`.
