# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/avx512fp16/test_complex_returning.c

## Purpose
- Tests how avx512fp16 returns C complex values composed of _Float16, float, double, and long double elements.

## Important APIs/Data Structures
- Notable entry points in this file: `=`, `aj_f16_times2`, `aj_f_times2`, `aj_d_times2`, `aj_ld_times2`, `do_test`.

## Control Flow
- Helper functions build complex results by scaling their inputs, `do_test` routes each call through the return-capture harness, and the test asserts that real/imaginary parts appear in the expected register classes for each precision.

## Dependencies
- Direct includes: `avx512fp16-xmm-check.h`, `defines.h`.

## Integration Points
- No additional file-local details were exposed beyond the direct source text.

## Risks
- No additional file-local details were exposed beyond the direct source text.

## Test/Build Signals
- Primary signal is successful execution through the family harness: `do_test` completes, assertions stay quiet, and the header-provided `main` returns normally.
