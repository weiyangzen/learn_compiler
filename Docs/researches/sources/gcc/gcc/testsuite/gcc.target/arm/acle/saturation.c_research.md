# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/saturation.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/acle/saturation.c` checks ARM ACLE support for saturation, mainly by compiling helper functions and validating that GCC emits the expected instructions or diagnostics.

## Important APIs/Data Structures
- Defined functions: `test_ssat, test_usat, test_sat_occur, test_set_sat`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (test_ssat, test_usat, test_sat_occur, test_set_sat). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 5 assembly-related scans.

## Dependencies
Included headers: `<arm_acle.h>`. Option bundles injected by the testsuite: `arm_sat`. Effective-target prerequisites: `arm_sat_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-add-options`: `arm_sat`.
- `dg-require-effective-target`: `arm_sat_ok`.
- `dg-final` checks: 5 parsed directives, including 5 raw scans, 4 counted scans, 0 negative scans, and 0 function-body regex checks.
