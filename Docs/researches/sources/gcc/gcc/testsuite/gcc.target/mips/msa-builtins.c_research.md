# Research: sources/gcc/gcc/testsuite/gcc.target/mips/msa-builtins.c

## Purpose
Test builtins for MIPS MSA ASE instructions. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Preprocessor helpers: `U5MAX`, `U8MAX`, `S5MAX`, `v16i8_DF`, `v8i16_DF`, `v4i32_DF`, `v2i64_DF`, `v16u8_DF`, `v8u16_DF`, `v4u32_DF`.
Builtins or target intrinsics: `__builtin_msa_`, `__builtin_msa_cfcmsa`, `__builtin_msa_ctcmsa`, `__builtin_shuffle`.

## Control flow
There is no substantial runtime control flow; the test is driven by declarations, initializers, or diagnostics that are validated after compilation.

## Dependencies
Backend configuration is primarily supplied by `-mno-mips16 -mfp64 -mhard-float -mmsa`. Headers pulled in by the test: `msa.h`. Compiler builtins under test: `__builtin_msa_`, `__builtin_msa_cfcmsa`, `__builtin_msa_ctcmsa`, `__builtin_shuffle`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-mno-mips16 -mfp64 -mhard-float -mmsa`.
- Post-compile validation uses `assembler` x1; `assembler-times` x553. Representative patterns include `msa_addv_b`, `msa_addv_h`, `msa_addv_w`, `msa_addv_d`, `msa_addvi_b`, `msa_addvi_h`.
