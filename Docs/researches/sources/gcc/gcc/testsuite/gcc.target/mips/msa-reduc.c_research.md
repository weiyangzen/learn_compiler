# Research: sources/gcc/gcc/testsuite/gcc.target/mips/msa-reduc.c

## Purpose
Test reduc support for MIPS MSA ASE with shf.FMT. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Preprocessor helpers: `D_TY_CALC`, `D_TY_BIT`, `D_TY`.
Attributes that shape ABI or codegen: `aligned (16`.

## Control flow
Executable flow is introduced through macro expansion rather than direct top-level function bodies; the macro-generated bodies contain the loops or memory operations that drive the code-generation check.

## Dependencies
Backend configuration is primarily supplied by `-mfp64 -mhard-float -mmsa -ffast-math`. Headers pulled in by the test: `stdint.h`. Source-level attributes steering lowering: `aligned (16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. The file already encodes optimization or target exclusions, which means coverage is intentionally partial and regressions can hide outside the exercised option set.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-mfp64 -mhard-float -mmsa -ffast-math`.
- Skip conditions: auto-vectorization test.
- Post-compile validation uses `assembler-times` x54. Representative patterns include `min_int8_t`, `max_int8_t`, `min_uint8_t`, `max_uint8_t`, `min_int16_t`, `max_int16_t`.
