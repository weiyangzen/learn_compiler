# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10_2-vminmaxbf16-2.h

## Purpose
Defines the shared test implementation for `vminmaxbf16` so companion wrapper sources can instantiate the same logic at different AVX10.2 vector widths.

## Important APIs/Data Structures
Defined functions: CALC, TEST. Important types/macros visible in this file: SIZE. File-scope data used by the test: void static, void, int i, sign, MASK_TYPE mask = MASK_VALUE, __bf16 res_ref[SIZE].

## Control Flow
The test initializes inputs in one or more loops, often materializing scalar reference data lane by lane before invoking the vector intrinsic or compiled expression under test. A helper routine computes the reference result in scalar C so the `TEST` or `avx2_test` body can compare the vectorized result against known-good data.

## Dependencies
Headers or reused sources: avx10-helper.h, stdbool.h, avx10-minmax-helper.h, avx512f-mask-type.h. The header depends on preprocessor state supplied by the includer, especially width-selection macros like `AVX512F_LEN`, optional `AVX512VL`, and helper macros from `avx10-helper.h`.

## Integration Points
Its primary integration point is the companion wrapper `.c` file, which includes this header multiple times with different width macros so the same `TEST` body is compiled into several ISA-width variants.

## Risks
Floating-point edge cases matter here: rounding mode, NaN handling, saturation behavior, and helper conversion routines must match the instruction semantics exactly or the reference comparison will drift. Masked variants add lane-state risk because the test must distinguish newly computed lanes from lanes that should be merged from the destination or zeroed. The wrapper/header split relies on preprocessor discipline; a wrong width macro or include order can silently test the wrong encoding family.

## Test/Build Signals
No explicit DejaGNU directives were found in the file body.
