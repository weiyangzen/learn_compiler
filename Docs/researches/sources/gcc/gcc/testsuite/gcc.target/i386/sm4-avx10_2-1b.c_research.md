# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sm4-avx10_2-1b.c

## Purpose
This compile-only test extends SM4 lowering coverage to 512-bit AVX10.2 vector forms, ensuring GCC emits ZMM-based `vsm4key4` and `vsm4rnds4`.

## Important APIs/Data Structures
The file uses volatile `__m512i x, y, z` and the intrinsics `_mm512_sm4key4_epi32` and `_mm512_sm4rnds4_epi32`.

## Control Flow
`sm4_test` computes a 512-bit key-schedule step and a 512-bit rounds step, storing both into the volatile destination `x`. The final assembler scans require one ZMM-form `vsm4key4` and one ZMM-form `vsm4rnds4`.

## Dependencies
It depends on `<immintrin.h>`, `-mavx10.2`, and GCC backend support for AVX10.2 SM4 vector instructions.

## Integration Points
This file complements `sm4-avx10_2-1.c` by covering width expansion to 512 bits instead of register-numbering behavior.

## Risks
The test remains lowering-only and does not validate semantics. Any change in mnemonic or printed register class would affect the regex.

## Test/Build Signals
Success is compile-only generation with matching ZMM `vsm4key4` and `vsm4rnds4` instructions.
