# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sm4key4-2.c

## Purpose
This runtime test validates the 128-bit and 256-bit SM4 key-schedule intrinsic `_mm{,256}_sm4key4_epi32` against scalar reference logic from the shared SM4 harness.

## Important APIs/Data Structures
The file defines a tag variable `char key;`, instantiates `SM4_FUNC(key)`, and relies on `SM4_AVX_SIMULATE(key)` inside `sm4_test`.

## Control Flow
`sm4_test` expands the simulation macro, which constructs fixed XMM and YMM inputs, calls the intrinsic forms, computes expected outputs with `compute_sm4key4`, and aborts on any mismatch. The harness `main` from `sm4-check.h` handles CPU feature gating.

## Dependencies
It depends entirely on `sm4-check.h` for the reference algorithm, vector unions, and runtime harness.

## Integration Points
This is the concrete semantic test for the SM4 key schedule in AVX-width forms below 512 bits.

## Risks
Most logic is macro-generated and hidden in the header, so local readability is low. A bug in the shared macro body affects both this test and its AVX10.2 counterpart.

## Test/Build Signals
Success is runtime completion on SM4-capable hardware with no abort from the intrinsic/reference comparisons.
