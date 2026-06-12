# Research: sources/gcc/gcc/testsuite/gcc.target/mips/msa.c

## Purpose
Test MIPS MSA ASE instructions. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Preprocessor helpers: `v16i8_DF`, `v8i16_DF`, `v4i32_DF`, `v2i64_DF`, `v16u8_DF`, `v8u16_DF`, `v4u32_DF`, `v2u64_DF`, `v16i8_IN`, `v8i16_IN`.
Attributes that shape ABI or codegen: `vector_size(16`.

## Control flow
There is no substantial runtime control flow; the test is driven by declarations, initializers, or diagnostics that are validated after compilation.

## Dependencies
Backend configuration is primarily supplied by `-mno-mips16 -mfp64 -mhard-float -mmsa -fexpensive-optimizations -fcommon`. Source-level attributes steering lowering: `vector_size(16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-mno-mips16 -mfp64 -mhard-float -mmsa -fexpensive-optimizations -fcommon`.
- Skip conditions: madd and msub need combine.
- Post-compile validation uses `assembler-times` x408. Representative patterns include `comm`, `test0_v16i8`, `test0_v8i16`, `test0_v4i32`, `test0_v2i64`, `test0_v16u8`.
