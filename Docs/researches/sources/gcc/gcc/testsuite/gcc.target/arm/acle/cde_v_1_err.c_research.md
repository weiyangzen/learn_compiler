# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/cde_v_1_err.c

## Purpose
Test the CDE ACLE intrinsic. In context, `sources/gcc/gcc/testsuite/gcc.target/arm/acle/cde_v_1_err.c` is a target-specific acle test for the ARM GCC backend.

## Important APIs/Data Structures
- Defined functions: `test_coproc_range, test_imm_range, test_coproc_match_1, test_coproc_match_2, test_coproc_match_3, test_coproc_match_4, test_coproc_match_5, test_coproc_match_6, test_coproc_match_7, test_coproc_match_0`.
- Builtins or intrinsics under test: `__arm_vcx1_u32, __arm_vcx1a_u32, __arm_vcx2_u32, __arm_vcx2a_u32, __arm_vcx3_u32, __arm_vcx3a_u32, __arm_vcx1d_u64, __arm_vcx1da_u64, __arm_vcx2d_u64, __arm_vcx2da_u64, __arm_vcx3d_u64, __arm_vcx3da_u64`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (test_coproc_range, test_imm_range, test_coproc_match_1, test_coproc_match_2, test_coproc_match_3, test_coproc_match_4, test_coproc_match_5, test_coproc_match_6, and 2 more). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Included headers: `"arm_cde.h"`. Option bundles injected by the testsuite: `arm_v8m_main_cde_fp`. Effective-target prerequisites: `arm_v8m_main_cde_fp_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"arm_cde.h"`. Negative cases integrate with GCC diagnostics, so parser and semantic error paths are part of the contract.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Diagnostic tests are sensitive to wording, column placement, and optimization-dependent error paths.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-add-options`: `arm_v8m_main_cde_fp`.
- `dg-require-effective-target`: `arm_v8m_main_cde_fp_ok`.
- Expected diagnostics: `coproc must be a constant immediate in range \[0-7\], argument [2-5] to '__builtin_arm_vcx1si' must be a constant immediate in range \[0-2047\], argument [2-5] to '__builtin_arm_vcx1asi' must be a constant immediate in range \[0-2047\], argument [2-5] to '__builtin_arm_vcx2si' must be a constant immediate in range \[0-63\], argument [2-5] to '__builtin_arm_vcx2asi' must be a constant immediate in range \[0-63\], argument [2-5] to '__builtin_arm_vcx3si' must be a constant immediate in range \[0-7\], and 15 more`.
- `dg-final` checks: 0 parsed directives, including 0 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
