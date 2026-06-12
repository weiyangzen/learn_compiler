# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/cde-mve-error-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/acle/cde-mve-error-2.c` checks ARM ACLE support for cde mve error 2, mainly by compiling helper functions and validating that GCC emits the expected instructions or diagnostics.

## Important APIs/Data Structures
- Defined functions: `test_bad_immediates`.
- Builtins or intrinsics under test: `__arm_vcx1q_u8, __arm_vcx1qa, __arm_vcx2q, __arm_vcx2q_u8, __arm_vcx2qa, __arm_vcx3q_u8, __arm_vcx3q, __arm_vcx3qa, __arm_vcx1q_m, __arm_vcx1qa_m, __arm_vcx2q_m, __arm_vcx2qa_m, and 2 more`.
- Vector or lane-oriented types referenced: `uint32x4_t`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (test_bad_immediates). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Included headers: `"arm_cde.h"`. Direct compile options: `"-fpermissive"`. Option bundles injected by the testsuite: `arm_v8_1m_main_cde_mve_fp`. Effective-target prerequisites: `arm_v8_1m_main_cde_mve_fp_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"arm_cde.h"`. Negative cases integrate with GCC diagnostics, so parser and semantic error paths are part of the contract.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Diagnostic tests are sensitive to wording, column placement, and optimization-dependent error paths.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-options`: `"-fpermissive"`.
- `dg-add-options`: `arm_v8_1m_main_cde_mve_fp`.
- `dg-require-effective-target`: `arm_v8_1m_main_cde_mve_fp_ok`.
- Expected diagnostics: `coprocessor 1 is not enabled with \+cdecp1, coproc must be a constant immediate in range \[0-7\] enabled with .\+cdecp<N>., argument 2 to '__builtin_arm_vcx1qv16qi' must be a constant immediate in range \[0-4095\], argument 3 to '__builtin_arm_vcx1qav16qi' must be a constant immediate in range \[0-4095\], argument 3 to '__builtin_arm_vcx2qv16qi' must be a constant immediate in range \[0-127\], argument 4 to '__builtin_arm_vcx2qav16qi' must be a constant immediate in range \[0-127\], and 8 more`.
- `dg-final` checks: 0 parsed directives, including 0 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
