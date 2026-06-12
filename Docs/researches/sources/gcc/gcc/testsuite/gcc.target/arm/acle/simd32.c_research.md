# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/simd32.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/acle/simd32.c` checks ARM ACLE support for simd32, mainly by compiling helper functions and validating that GCC emits the expected instructions or diagnostics.

## Important APIs/Data Structures
- Defined functions: `test_sxtab16, test_sxtb16, test_qadd8, test_qsub8, test_shadd8, test_shsub8, test_uhadd8, test_uhsub8, test_uqadd8, test_uqsub8, and 44 more`.
- Vector or lane-oriented types referenced: `int16x2_t, int8x4_t, uint8x4_t, uint16x2_t`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (test_sxtab16, test_sxtb16, test_qadd8, test_qsub8, test_shadd8, test_shsub8, test_uhadd8, test_uhsub8, and 46 more). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 54 assembly-related scans.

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
- `dg-final` checks: 54 parsed directives, including 54 raw scans, 54 counted scans, 0 negative scans, and 0 function-body regex checks.
