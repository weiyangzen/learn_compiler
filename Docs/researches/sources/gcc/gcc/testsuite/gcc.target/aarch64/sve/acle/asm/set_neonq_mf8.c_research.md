# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/set_neonq_mf8.c

## Purpose
Documents the GCC SVE ACLE asm test in `set_neonq_mf8`.

## Important APIs/Data Structures
- Intrinsics referenced: svmfloat8_t, svset_neonq, svset_neonq_mf8.

## Control Flow
- Straight-line macro-generated wrapper functions.

## Dependencies
- Depends on `test_sve_acle.h` and dejagnu assembly checking.

## Integration Points
- Part of the AArch64 SVE ACLE assembly regression suite.

## Risks
- Tight regexes are sensitive to backend code-shape changes.

## Test/Build Signals
- /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */
- Harness macros used: TEST_SET_NEONQ.
- Direct includes: #include "test_sve_acle.h".
- Named asm-check blocks begin with: set_neonq_mf8_z24, set_neonq_mf8_z4.
