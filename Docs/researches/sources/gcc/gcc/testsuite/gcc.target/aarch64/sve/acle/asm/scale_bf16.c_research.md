# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/scale_bf16.c

## Purpose
Checks that `scale_bf16` lowers scaling intrinsics for bfloat16 to `bfscale`, covering vector-vector and vector-scalar exponent forms.

## Important APIs/Data Structures
- Exercises typed intrinsics such as `svscale_bf16_m` together with overloaded `svscale_*` spellings.
- Uses `TEST_DUAL_Z, TEST_DUAL_Z_REV, TEST_UNIFORM_Z, TEST_UNIFORM_ZX` to cover vector operands and scalar/immediate exponent operands of type `int16_t`.

## Control Flow
- The file is organized by predication mode (`_m`, `_z`, `_x`) and then by exponent source: another vector, an `x0` scalar, a positive immediate, and a negative immediate.
- Untied and zeroing cases deliberately require `movprfx`; scalar/immediate forms first materialize the exponent into a temporary lane register before issuing `bfscale`.

## Dependencies
- Includes `test_sve_acle.h` and relies on its `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, and `TEST_UNIFORM_ZX` generators.
- This family may add `#pragma GCC target` feature requirements; the bf16 file additionally requires `+sve-bfscale` and optional SME2 compatibility pragmas.

## Integration Points
- Validates backend lowering of `bfscale` across merged, zeroing, and don’t-care predication forms.
- Checks both typed entry points and overloaded aliases so the frontend and backend agree on operand modes.

## Risks
- Feature gating errors can make the file assemble on unsupported targets or silently skip the intended instruction.
- Immediate/scalar materialization is backend-sensitive; extra setup moves or wrong scalar lane widths will fail the regexes.

## Test/Build Signals
- /* { dg-do assemble { target aarch64_asm_sve-bfscale_ok } } */
- /* { dg-do compile { target { ! aarch64_asm_sve-bfscale_ok } } } */
- /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */
- #pragma GCC target "+sve2,+sve-bfscale"
- #pragma GCC target "+sme2"
- Expected assembly signal: `bfscale` appears in every functional path, with scalar forms preceded by `mov` into a lane register.
- Harness macros used: TEST_DUAL_Z, TEST_DUAL_Z_REV, TEST_UNIFORM_Z, TEST_UNIFORM_ZX.
- Direct includes: #include "test_sve_acle.h".
- Target pragma: #pragma GCC target "+sve2,+sve-bfscale"
- Target pragma: #pragma GCC target "+sme2"
- Named asm-check blocks begin with: scale_bf16_m_tied1, scale_bf16_m_tied2, scale_bf16_m_untied, scale_w0_bf16_m_tied1, scale_w0_bf16_m_untied, scale_3_bf16_m_tied1, ....
