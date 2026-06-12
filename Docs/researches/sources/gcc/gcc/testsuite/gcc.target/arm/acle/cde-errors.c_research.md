# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/cde-errors.c

## Purpose
Test the Custom Datapath Extension ACLE intrinsic. In context, `sources/gcc/gcc/testsuite/gcc.target/arm/acle/cde-errors.c` is a target-specific acle test for the ARM GCC backend.

## Important APIs/Data Structures
- Defined functions: `test_cde`.
- Builtins or intrinsics under test: `__arm_cx1, __arm_cx1a, __arm_cx2, __arm_cx2a, __arm_cx3, __arm_cx3a, __arm_cx1d, __arm_cx1da, __arm_cx2d, __arm_cx2da, __arm_cx3d, __arm_cx3da`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (test_cde). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Included headers: `"arm_cde.h"`. Option bundles injected by the testsuite: `arm_v8m_main_cde`. Effective-target prerequisites: `arm_v8m_main_cde_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. It also composes with local testsuite helpers such as `"arm_cde.h"`. Negative cases integrate with GCC diagnostics, so parser and semantic error paths are part of the contract.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Diagnostic tests are sensitive to wording, column placement, and optimization-dependent error paths.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-add-options`: `arm_v8m_main_cde`.
- `dg-require-effective-target`: `arm_v8m_main_cde_ok`.
- Expected diagnostics: `coprocessor 7 is not enabled with \+cdecp7, coproc must be a constant immediate in range \[0-7\] enabled with .\+cdecp<N>., argument 2 to '__builtin_arm_cx1si' must be a constant immediate in range \[0-8191\], argument 3 to '__builtin_arm_cx1asi' must be a constant immediate in range \[0-8191\], argument 3 to '__builtin_arm_cx2si' must be a constant immediate in range \[0-511\], argument 4 to '__builtin_arm_cx2asi' must be a constant immediate in range \[0-511\], and 8 more`.
- `dg-final` checks: 0 parsed directives, including 0 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
