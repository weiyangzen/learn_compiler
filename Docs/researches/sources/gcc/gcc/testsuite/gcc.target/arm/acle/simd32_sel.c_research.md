# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/simd32_sel.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/acle/simd32_sel.c` checks ARM ACLE support for simd32 sel, mainly by compiling helper functions and validating that GCC emits the expected instructions or diagnostics.

## Important APIs/Data Structures
- Defined functions: `test_sel`.
- Vector or lane-oriented types referenced: `int8x4_t, uint8x4_t`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (test_sel). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 2 assembly-related scans.

## Dependencies
Included headers: `<arm_acle.h>`. Option bundles injected by the testsuite: `arm_simd32`. Effective-target prerequisites: `arm_simd32_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-add-options`: `arm_simd32`.
- `dg-require-effective-target`: `arm_simd32_ok`.
- `dg-final` checks: 2 parsed directives, including 2 raw scans, 2 counted scans, 0 negative scans, and 0 function-body regex checks.
