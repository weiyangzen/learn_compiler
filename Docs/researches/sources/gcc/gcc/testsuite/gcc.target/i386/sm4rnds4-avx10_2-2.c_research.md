# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sm4rnds4-avx10_2-2.c

## Purpose
This runtime AVX10.2 test validates `_mm512_sm4rnds4_epi32`, the 512-bit four-round SM4 intrinsic, against the shared scalar reference model.

## Important APIs/Data Structures
It defines `AVX10_2`, includes `sm4-check.h`, declares `char rnds;`, instantiates `SM4_FUNC(rnds)`, and uses `SM4_AVX10_SIMULATE(rnds)`.

## Control Flow
`sm4_avx10_test` runs the 512-bit simulation macro. That macro builds fixed 16-lane inputs, executes `_mm512_sm4rnds4_epi32`, computes the expected 16-word destination with the scalar `compute_sm4rnds4`, and aborts on mismatch. The shared `main` enforces SM4 and AVX10.2 feature checks.

## Dependencies
It depends on `sm4-check.h`, AVX10.2 support, and the 512-bit vector comparison helpers in `m512-check.h`.

## Integration Points
This file is the AVX10.2 semantic companion to `sm4rnds4-2.c`, reusing the same reference machinery at a wider vector width.

## Risks
The test inherits the maintenance complexity of the shared macro harness and only exercises one fixed input set. Any harness bug has cross-file impact.

## Test/Build Signals
Success is runtime completion on SM4+AVX10.2 hardware with no abort.
