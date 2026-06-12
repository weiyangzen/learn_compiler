# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10_2-vpdpbuud-2.h

## Purpose
Defines the shared test implementation for `vpdpbuud` so companion wrapper sources can instantiate the same logic at different AVX10.2 vector widths.

## Important APIs/Data Structures
Defined functions: CALC, TEST. Key intrinsics or builtin entry points: _dpbuud_epi32, _mask_dpbuud_epi32, _maskz_dpbuud_epi32. Important types/macros visible in this file: SIZE. File-scope data used by the test: static void, unsigned short tempres[SRC_SIZE], r[i] = test, void, int i, MASK_TYPE mask = MASK_VALUE, int res_ref[SIZE], res_ref2[SIZE], src1.a[i] = 10 + 3 * i * i, and 4 more.

## Control Flow
The test initializes inputs in one or more loops, often materializing scalar reference data lane by lane before invoking the vector intrinsic or compiled expression under test. A helper routine computes the reference result in scalar C so the `TEST` or `avx2_test` body can compare the vectorized result against known-good data. The main test path then executes the intrinsic or vector expression variants named in the file and checks the result immediately, typically with union-based comparators plus `abort()` on mismatch. Masked and mask-zero forms are exercised separately when present, so the control flow validates both lane computation and inactive-lane preservation/zeroing semantics.

## Dependencies
Headers or reused sources: avx10-helper.h, avx512f-mask-type.h. The header depends on preprocessor state supplied by the includer, especially width-selection macros like `AVX512F_LEN`, optional `AVX512VL`, and helper macros from `avx10-helper.h`.

## Integration Points
Its primary integration point is the companion wrapper `.c` file, which includes this header multiple times with different width macros so the same `TEST` body is compiled into several ISA-width variants. The source also integrates directly with the x86 intrinsic interface through calls such as _dpbuud_epi32, _mask_dpbuud_epi32, _maskz_dpbuud_epi32.

## Risks
Masked variants add lane-state risk because the test must distinguish newly computed lanes from lanes that should be merged from the destination or zeroed. The wrapper/header split relies on preprocessor discipline; a wrong width macro or include order can silently test the wrong encoding family.

## Test/Build Signals
No explicit DejaGNU directives were found in the file body.
