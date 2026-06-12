# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/scale_f64.c

## Purpose
Checks that `scale_f64` lowers scaling intrinsics for 64-bit float to `fscale`, covering vector-vector and vector-scalar exponent forms.

## Important APIs/Data Structures
- Exercises typed intrinsics such as `svscale_f64_m` together with overloaded `svscale_*` spellings.
- Uses `TEST_DUAL_Z, TEST_DUAL_Z_REV, TEST_UNIFORM_Z, TEST_UNIFORM_ZX` to cover vector operands and scalar/immediate exponent operands of type `int64_t`.

## Control Flow
- The file is organized by predication mode (`_m`, `_z`, `_x`) and then by exponent source: another vector, an `x0` scalar, a positive immediate, and a negative immediate.
- Untied and zeroing cases deliberately require `movprfx`; scalar/immediate forms first materialize the exponent into a temporary lane register before issuing `fscale`.

## Dependencies
- Includes `test_sve_acle.h` and relies on its `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, and `TEST_UNIFORM_ZX` generators.
- Uses standard SVE ACLE test harness machinery plus dejagnu assembly matching.

## Integration Points
- Validates backend lowering of `fscale` across merged, zeroing, and don’t-care predication forms.
- Checks both typed entry points and overloaded aliases so the frontend and backend agree on operand modes.

## Risks
- Feature gating errors can make the file assemble on unsupported targets or silently skip the intended instruction.
- Immediate/scalar materialization is backend-sensitive; extra setup moves or wrong scalar lane widths will fail the regexes.

## Test/Build Signals
- /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */
- Expected assembly signal: `fscale` appears in every functional path, with scalar forms preceded by `mov` into a lane register.
- Harness macros used: TEST_DUAL_Z, TEST_DUAL_Z_REV, TEST_UNIFORM_Z, TEST_UNIFORM_ZX.
- Direct includes: #include "test_sve_acle.h".
- Named asm-check blocks begin with: scale_f64_m_tied1, scale_f64_m_tied2, scale_f64_m_untied, scale_x0_f64_m_tied1, scale_x0_f64_m_untied, scale_3_f64_m_tied1, ....
