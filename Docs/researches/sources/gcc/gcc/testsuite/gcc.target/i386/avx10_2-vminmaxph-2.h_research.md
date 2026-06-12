# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10_2-vminmaxph-2.h

## Purpose
Defines the shared test implementation for `vminmaxph` so companion wrapper sources can instantiate the same logic at different AVX10.2 vector widths.

## Important APIs/Data Structures
Defined functions: CALC, TEST. Key intrinsics or builtin entry points: _Float16. Important types/macros visible in this file: SIZE. File-scope data used by the test: void static, void, int i, sign, MASK_TYPE mask = MASK_VALUE, _Float16 res_ref[SIZE].

## Control Flow
The test initializes inputs in one or more loops, often materializing scalar reference data lane by lane before invoking the vector intrinsic or compiled expression under test. A helper routine computes the reference result in scalar C so the `TEST` or `avx2_test` body can compare the vectorized result against known-good data. The main test path then executes the intrinsic or vector expression variants named in the file and checks the result immediately, typically with union-based comparators plus `abort()` on mismatch.

## Dependencies
Headers or reused sources: avx10-helper.h, stdbool.h, avx10-minmax-helper.h, avx512f-mask-type.h. The header depends on preprocessor state supplied by the includer, especially width-selection macros like `AVX512F_LEN`, optional `AVX512VL`, and helper macros from `avx10-helper.h`.

## Integration Points
Its primary integration point is the companion wrapper `.c` file, which includes this header multiple times with different width macros so the same `TEST` body is compiled into several ISA-width variants. The source also integrates directly with the x86 intrinsic interface through calls such as _Float16.

## Risks
Floating-point edge cases matter here: rounding mode, NaN handling, saturation behavior, and helper conversion routines must match the instruction semantics exactly or the reference comparison will drift. Masked variants add lane-state risk because the test must distinguish newly computed lanes from lanes that should be merged from the destination or zeroed. The wrapper/header split relies on preprocessor discipline; a wrong width macro or include order can silently test the wrong encoding family.

## Test/Build Signals
No explicit DejaGNU directives were found in the file body.
