# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/cde-mve-error-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/acle/cde-mve-error-3.c` checks ARM ACLE support for cde mve error 3, mainly by compiling helper functions and validating that GCC emits the expected instructions or diagnostics.

## Important APIs/Data Structures
- Defined functions: `test, test3`.
- Builtins or intrinsics under test: `__arm_vcx1qa, __arm_vcx2q, __arm_vcx2q_u8, __arm_vcx2qa, __arm_vcx3q_u8, __arm_vcx3q, __arm_vcx3qa, __arm_vcx1qa_m, __arm_vcx2q_m, __arm_vcx2qa_m, __arm_vcx3q_m, __arm_vcx3qa_m`.
- Vector or lane-oriented types referenced: `uint64x2_t`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (test, test3). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Included headers: `"arm_cde.h"`. Option bundles injected by the testsuite: `arm_v8_1m_main_cde_mve_fp`. Effective-target prerequisites: `arm_v8_1m_main_cde_mve_fp_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"arm_cde.h"`. Negative cases integrate with GCC diagnostics, so parser and semantic error paths are part of the contract.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Diagnostic tests are sensitive to wording, column placement, and optimization-dependent error paths.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-add-options`: `arm_v8_1m_main_cde_mve_fp`.
- `dg-require-effective-target`: `arm_v8_1m_main_cde_mve_fp_ok`.
- Expected diagnostics: `{argument 2 to function '__builtin_arm_vcx1qav16qi' is of type 'uint32_t' {aka '(?:long )?unsigned int'} which is not known to be 128 bits wide} "" { target *-*-* } 11, {incompatible type for argument 2 of '__builtin_arm_vcx1qav16qi'} "" { target *-*-* } 11, {argument 2 to function '__builtin_arm_vcx2qv16qi' is of type 'uint32_t' {aka '(?:long )?unsigned int'} which is not known to be 128 bits wide} "" { target *-*-* } 12, {incompatible type for argument 2 of '__builtin_arm_vcx2qv16qi'} "" { target *-*-* } 12, {argument 2 to function '__builtin_arm_vcx2qv16qi' is of type 'uint32_t' {aka '(?:long )?unsigned int'} which is not known to be 128 bits wide} "" { target *-*-* } 13, {incompatible type for argument 2 of '__builtin_arm_vcx2qv16qi'} "" { target *-*-* } 13, and 43 more`.
- `dg-final` checks: 0 parsed directives, including 0 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
