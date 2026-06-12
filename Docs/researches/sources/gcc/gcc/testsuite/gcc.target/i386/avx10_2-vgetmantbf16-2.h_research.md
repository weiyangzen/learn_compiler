# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10_2-vgetmantbf16-2.h

## Purpose
Defines the shared test implementation for `vgetmantbf16` so companion wrapper sources can instantiate the same logic at different AVX10.2 vector widths.

## Important APIs/Data Structures
Defined functions: TEST. Key intrinsics or builtin entry points: _getmant_pbh, _MM_MANT_NORM_1_2, _MM_MANT_SIGN_src, _mask_getmant_pbh, _maskz_getmant_pbh. Important types/macros visible in this file: SIZE. File-scope data used by the test: void, int i, MASK_TYPE mask = MASK_VALUE, unsigned short res_ref[SIZE], res_ref2[SIZE], res1.a[i] = 5.0, res2.a[i] = DEFAULT_VALUE, res3.a[i] = DEFAULT_VALUE, src1.a[i] = 0.5, and 1 more.

## Control Flow
The test initializes inputs in one or more loops, often materializing scalar reference data lane by lane before invoking the vector intrinsic or compiled expression under test. The main test path then executes the intrinsic or vector expression variants named in the file and checks the result immediately, typically with union-based comparators plus `abort()` on mismatch. Masked and mask-zero forms are exercised separately when present, so the control flow validates both lane computation and inactive-lane preservation/zeroing semantics.

## Dependencies
Headers or reused sources: avx10-helper.h, avx512f-mask-type.h. The header depends on preprocessor state supplied by the includer, especially width-selection macros like `AVX512F_LEN`, optional `AVX512VL`, and helper macros from `avx10-helper.h`.

## Integration Points
Its primary integration point is the companion wrapper `.c` file, which includes this header multiple times with different width macros so the same `TEST` body is compiled into several ISA-width variants. The source also integrates directly with the x86 intrinsic interface through calls such as _getmant_pbh, _MM_MANT_NORM_1_2, _MM_MANT_SIGN_src, _mask_getmant_pbh, _maskz_getmant_pbh.

## Risks
Floating-point edge cases matter here: rounding mode, NaN handling, saturation behavior, and helper conversion routines must match the instruction semantics exactly or the reference comparison will drift. Masked variants add lane-state risk because the test must distinguish newly computed lanes from lanes that should be merged from the destination or zeroed. The wrapper/header split relies on preprocessor discipline; a wrong width macro or include order can silently test the wrong encoding family.

## Test/Build Signals
No explicit DejaGNU directives were found in the file body.
