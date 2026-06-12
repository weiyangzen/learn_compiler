# Research: sources/gcc/gcc/testsuite/gcc.target/mips/msa-fmadd-o32.c

## Purpose
MIPS SIMD Architecture (MSA) code-generation test that checks how GCC lowers vector operations in msa-fmadd-o32.c under the requested ABI and ISA flags.

## Important APIs/data structures
Top-level functions: `maddv_b_msa`, `maddv_h_msa`, `maddv_w_msa`, `maddv_d_msa`, `msubv_b_msa`, `msubv_h_msa`, `msubv_w_msa`, `msubv_d_msa`, `fmadd_w_msa`, `fmadd_d_msa`, `fmsub_w_msa`, `fmsub_d_msa`.
Builtins or target intrinsics: `__builtin_msa_fmadd_d`, `__builtin_msa_fmadd_w`, `__builtin_msa_fmsub_d`, `__builtin_msa_fmsub_w`, `__builtin_msa_maddv_b`, `__builtin_msa_maddv_d`, `__builtin_msa_maddv_h`, `__builtin_msa_maddv_w`, `__builtin_msa_msubv_b`, `__builtin_msa_msubv_d`.
Attributes that shape ABI or codegen: `vector_size(16`.

## Control flow
Top-level flow is split across 12 small function(s): `maddv_b_msa`, `maddv_h_msa`, `maddv_w_msa`, `maddv_d_msa`, `msubv_b_msa`, `msubv_h_msa`, `msubv_w_msa`, `msubv_d_msa`, plus 4 more. Builtin-driven behavior is exercised through `__builtin_msa_fmadd_d`, `__builtin_msa_fmadd_w`, `__builtin_msa_fmsub_d`, `__builtin_msa_fmsub_w`, `__builtin_msa_maddv_b`, `__builtin_msa_maddv_d`, so control flow is secondary to the required instruction mapping.

## Dependencies
Backend configuration is primarily supplied by `-mabi=32 -mfp64 -mhard-float -mmsa -EL -flax-vector-conversions`. Compiler builtins under test: `__builtin_msa_fmadd_d`, `__builtin_msa_fmadd_w`, `__builtin_msa_fmsub_d`, `__builtin_msa_fmsub_w`, `__builtin_msa_maddv_b`, `__builtin_msa_maddv_d`, `__builtin_msa_maddv_h`, `__builtin_msa_maddv_w`. Source-level attributes steering lowering: `vector_size(16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-mabi=32 -mfp64 -mhard-float -mmsa -EL -flax-vector-conversions`.
- Skip conditions: uses global registers.
- Post-compile validation uses `assembler` x12. Representative patterns include `maddv.b`, `maddv.h`, `maddv.w`, `maddv.d`, `msubv.b`, `msubv.h`.
