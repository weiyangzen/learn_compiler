# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sm4rnds4-2.c

## Purpose
This runtime test validates the 128-bit and 256-bit SM4 round intrinsic `_mm{,256}_sm4rnds4_epi32` using the shared scalar reference generator for round transformations.

## Important APIs/Data Structures
It declares `char rnds;`, instantiates `SM4_FUNC(rnds)`, and uses `SM4_AVX_SIMULATE(rnds)` inside `sm4_test`.

## Control Flow
`sm4_test` expands to a pair of intrinsic/reference comparisons for XMM and YMM widths. Each comparison loads fixed vectors, executes the intrinsic, computes the expected output with `compute_sm4rnds4`, and aborts on mismatch. The shared harness handles CPU gating.

## Dependencies
The file depends on `sm4-check.h` and the macro-generated reference logic it provides.

## Integration Points
This is the non-AVX10 runtime semantic counterpart of the compile-only lowering checks in `sm4-1.c`.

## Risks
The macro-heavy structure keeps the local file very small but also means the actual behavior is indirect. Shared-header defects would affect this test and the AVX10.2 variant simultaneously.

## Test/Build Signals
Success is execution on an SM4-capable host with no abort from XMM or YMM comparisons.
