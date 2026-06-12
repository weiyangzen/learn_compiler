# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/annotate_5.c

## Purpose
Exercises the AArch64 SVE procedure-call standard annotation path by returning SVE-valued results that should force `.variant_pcs` emission. The active DejaGNU mode is `compile`.

## Important APIs/Data Structures
- SVE data types touched: `svint8_t` (signed 8-bit scalable vector), `svint16_t` (signed 16-bit scalable vector), `svint32_t` (signed 32-bit scalable vector), `svint64_t` (signed 64-bit scalable vector), `svuint8_t` (unsigned 8-bit scalable vector), `svuint16_t` (unsigned 16-bit scalable vector), `svuint32_t` (unsigned 32-bit scalable vector), `svuint64_t` (unsigned 64-bit scalable vector), `svmfloat8_t` (mfloat8 scalable vector), `svbfloat16_t` (bfloat16 scalable vector), `svfloat16_t` (half-precision scalable vector), `svfloat32_t` (single-precision scalable vector), ....
- Defined entry points/helpers: `fn_s8`, `fn_s16`, `fn_s32`, `fn_s64`, `fn_u8`, `fn_u16`, `fn_u32`, `fn_u64`, `fn_mf8`, `fn_bf16`, `fn_f16`, `fn_f32`, ....

## Control Flow
- The file is self-contained and relies on DejaGNU directives plus local functions/macros to shape compiler output.
- Final `scan-assembler` directives (52 total) define success by requiring or forbidding specific opcodes, addressing modes, or tuple-memory forms.

## Dependencies
- System headers: `<arm_sve.h>`.

## Integration Points
- Each return helper integrates with the assembler annotation phase by exposing one SVE-valued symbol that should receive `.variant_pcs`.

## Risks
- The main risk is that the test encodes a specific code-generation strategy, so backend refactors can change the observed assembly without changing correctness.

## Test/Build Signals
- Mode: `compile`.
- ABI annotation signal: expects `.variant_pcs` entries in assembly output.
