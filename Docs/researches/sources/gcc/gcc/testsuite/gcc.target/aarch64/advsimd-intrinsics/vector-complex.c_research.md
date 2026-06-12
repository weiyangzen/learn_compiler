# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vector-complex.c

## Purpose
This compile-only file enumerates complex-number AdvSIMD intrinsics such as `vcadd_rot90_f32, vcaddq_rot90_f32, vcaddq_rot90_f64, vcadd_rot270_f32, vcaddq_rot270_f32, vcaddq_rot270_f64` and expects GCC to emit the corresponding complex arithmetic instructions. Each function is a single wrapper call so instruction selection is isolated.

## Important APIs/Data Structures
- Visible intrinsic entry points include `vcadd_rot90_f32`, `vcaddq_rot90_f32`, `vcaddq_rot90_f64`, `vcadd_rot270_f32`, `vcaddq_rot270_f32`, `vcaddq_rot270_f64`, `vcmla_f32`, `vcmlaq_f32`.
- Locally declared functions include `test_vcadd_rot90_f32`, `test_vcaddq_rot90_f32`, `test_vcaddq_rot90_f64`, `test_vcadd_rot270_f32`, `test_vcaddq_rot270_f32`, `test_vcaddq_rot270_f64`, `test_vcmla_f32`, `test_vcmlaq_f32`.

## Control Flow
- Every function is a thin wrapper that immediately returns a single complex AdvSIMD intrinsic result.
- There is no runtime path; the test relies on compilation plus assembler/body scanning directives to confirm the selected opcodes and lane forms.

## Dependencies
- Direct includes: `arm_neon.h`.
- DejaGNU gating and options are embedded inline, for example `{ dg-do compile }`, `{ dg-require-effective-target arm_v8_3a_complex_neon_ok }`, `{ dg-add-options arm_v8_3a_complex_neon }`, `{ dg-additional-options "-O2 -save-temps" }`, `{ dg-final { scan-assembler-times {fcadd\tv[0-9]+.2d, v[0-9]+.2d, v[0-9]+.2d, #270} 1 { target { aarch64*-*-* } } } }`, `{ dg-final { scan-assembler-times {fcadd\tv[0-9]+.2d, v[0-9]+.2d, v[0-9]+.2d, #90} 1 { target { aarch64*-*-* } } } }`.

## Integration Points
- This source integrates with the GCC AArch64 DejaGNU testsuite rather than production compiler code.
- Assembler or function-body checks tie this file directly to GCC instruction selection and printed assembly stability.

## Risks
- The checks are sensitive to optimizer and printer changes because they assert specific opcode spellings, counts, or function-body shapes in assembly output.
- Coverage is target-dependent; unsupported FP16, BF16, dot-product, complex, or endianness configurations will skip the test entirely rather than exercising the code path.

## Test/Build Signals
- Build signal: the file is compile-only; success is determined by whether compilation emits or avoids the annotated diagnostics.
- Post-build signal: `dg-final` `scan-assembler` directives count specific instruction encodings in the generated assembly.
