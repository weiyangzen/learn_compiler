# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vxori.c

## Purpose
This file validates the immediate-byte XOR intrinsic `__lsx_vxori_b`. It checks that constant byte masks are broadcast across all lanes and XORed correctly with the input vector.

## Important APIs/Data Structures
The main data structure is `__m128i`. The only tested intrinsic is `__lsx_vxori_b`, and `ASSERTEQ_64` is used to confirm that the output vector matches the expected per-byte XOR result.

## Control Flow
`main` walks through a short list of literal masks and input vectors. Each block computes `__lsx_vxori_b` with one immediate constant and then compares the result to a hand-written reference vector.

## Dependencies
The file depends on `<lsxintrin.h>` and `../simd_correctness_check.h`. It is compiled with `-mlsx -w -fno-strict-aliasing`, matching the rest of the LSX intrinsic correctness tests.

## Integration Points
This test hits the LSX builtin path for immediate logical operations. It helps ensure that GCC encodes the immediate operand correctly and applies it lane-wise as the ISA expects.

## Risks
Only a handful of immediates are sampled, so an encoding issue tied to another constant could go unnoticed. The test checks semantic outputs and not the exact generated instruction text.

## Test/Build Signals
The build signal is successful compilation with LSX enabled. The runtime signal is `main` completing without `ASSERTEQ_64` reporting any mismatch.
