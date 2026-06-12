# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/dot_single_za32_mf8_vg1x2.c

## Purpose
This file checks single-vector ZA dot-product intrinsics such as `svdot_single_za32_mf8_vg1x2_fpm`, verifying that the single-source ACLE forms still select the expected `fdot` instruction variant.

## Important APIs/Data Structures
- Macro harness: `TEST_ZA_SINGLE`, `TEST_ZA_SINGLE_Z15`.
- ACLE intrinsics exercised: `svdot_single_za32_mf8_vg1x2_fpm`, `svdot_za32_vg1x2_fpm`.
- Key vector/scalar types visible in the file: `svmfloat8x2_t`, `svmfloat8_t`, `fpm_t`.
- Expected AArch64 instruction forms: `fdot`.

## Control Flow
Each `TEST_ZA_SINGLE` or `TEST_ZA_SINGLE_Z15` case is a one-instruction datapath after any necessary slice adjustment or `fpmr` programming. The file enumerates constant slices, register slices, slice arithmetic around the encoding boundary, and high source-register cases so the compiler has to prove it can preserve the compact single-source encoding.

## Dependencies
- `#include "test_sme2_acle.h"` supplies the local test macros used to materialize the wrapper functions and expose them to the testsuite harness.
- DejaGNU directives in the file: `{ dg-do assemble { target { aarch64_asm_sme-f8f32_ok } } }`, `{ dg-do compile { target { ! { aarch64_asm_sme-f8f32_ok } } } }`, `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- Target tuning inside the source: `#pragma GCC target "+sve2,+sme-f8f32"`.
- The in-file variant comment ties availability to: `__ARM_FEATURE_SME_F8F32`.

## Integration Points
- The file integrates with the GCC AArch64 testsuite through `check-function-bodies`, so its contract is the emitted assembly text rather than runtime output.
- It exercises the ACLE-to-backend mapping path: typed intrinsics and overloaded spellings are expected to converge on the same instruction selection.
- ZA forms also touch SME streaming-state code generation, including slice addressing and tuple-shape selection (`vgx2`/`vgx4`).
- FP8 variants additionally integrate with control-register sequencing via `fpmr` setup before the arithmetic or conversion instruction.

## Risks
- Slice arithmetic around `w8 + 8` and `w0 - 1` is a common encoding risk; these cases ensure the compiler materializes the slice correctly without changing the target instruction kind.
- FP8 variants also cover `fpmr` setup, while `z15` and `z16` cases expose spill and remap behaviour.
- Slice arithmetic and tuple grouping are encoded in the instruction spelling; a backend change can preserve semantics while targeting the wrong `vgx` shape or ZA element width.
- FP8 forms depend on both `fpmr` setup and the final arithmetic instruction; failure in either step can invalidate the intrinsic lowering.

## Test/Build Signals
- Build gating present in-file: `{ dg-do assemble { target { aarch64_asm_sme-f8f32_ok } } }`, `{ dg-do compile { target { ! { aarch64_asm_sme-f8f32_ok } } } }`, `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- The file emits 11 checked wrapper functions through `TEST_ZA_SINGLE`, `TEST_ZA_SINGLE_Z15`.
- Primary assembly mnemonics under test: `fdot`.
- Scenario coverage spans constant and register slices, slice offsets, `z15` spill/restore, and remapped high source registers.
