# Research: sources/gcc/gcc/testsuite/gcc.target/arm/acle/dsp_arith.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/acle/dsp_arith.c` checks ARM ACLE support for dsp arith, mainly by compiling helper functions and validating that GCC emits the expected instructions or diagnostics.

## Important APIs/Data Structures
- Defined functions: `test_qadd, test_qdbl, test_qsub, test_smlabb, test_smlabt, test_smlatb, test_smlatt, test_smlawb, test_smlawt`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (test_qadd, test_qdbl, test_qsub, test_smlabb, test_smlabt, test_smlatb, test_smlatt, test_smlawb, and 1 more). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 7 assembly-related scans.

## Dependencies
Included headers: `<arm_acle.h>`. Option bundles injected by the testsuite: `arm_dsp`. Effective-target prerequisites: `arm_dsp_ok`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-add-options`: `arm_dsp`.
- `dg-require-effective-target`: `arm_dsp_ok`.
- `dg-final` checks: 7 parsed directives, including 7 raw scans, 7 counted scans, 0 negative scans, and 0 function-body regex checks.
