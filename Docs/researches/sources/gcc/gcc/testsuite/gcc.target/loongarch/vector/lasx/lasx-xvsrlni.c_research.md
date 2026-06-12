# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsrlni.c

## Purpose
This file validates immediate-count narrowing logical right shift intrinsics. It is the logical analogue of `lasx-xvsrarni.c` and the immediate analogue of `lasx-xvsrln.c`, covering the most combined form of logical right shift in this local subset.

## Important APIs/Data Structures
- `__m256i`: active vector storage for all checked cases.
- `__lasx_xvsrlni_b_h`, `__lasx_xvsrlni_h_w`, `__lasx_xvsrlni_w_d`, `__lasx_xvsrlni_d_q`: immediate logical right shift with narrowing for successive width pairs, including `d_q`.
- `ASSERTEQ_64(__LINE__, expected, actual)`.

## Control Flow
The function is a long list of standalone cases. Every case:
1. Writes the input vectors and expected packed result.
2. Calls one `xvsrlni_*` intrinsic with a literal immediate.
3. Uses `ASSERTEQ_64` to verify the exact 256-bit output.

This file has especially broad immediate coverage, including zero, small, medium, and large constants across all supported width pairs. The checked outputs therefore validate three things at once: logical zero-fill shift semantics, width reduction, and immediate interpretation.

## Dependencies
- DejaGNU compile settings: `-mlasx -w -fno-strict-aliasing`.
- `../simd_correctness_check.h`.
- `<lasxintrin.h>`.

## Integration Points
This source closes the local matrix of right-shift tests:
- `xvsrl` vs. `xvsrar`: logical vs. arithmetic.
- `...i` vs. non-`...i`: immediate vs. vector shift counts.
- `...n...` vs. same-width: narrowing vs. non-narrowing.

Because of that, failures here can indicate issues shared with several neighboring files, especially in common lowering paths for immediate narrowing operations.

## Risks
- The file is dense and expectation-heavy; reviewing correctness from the raw constants alone is difficult.
- Large immediate values in `d_q` cases likely rely on operand-width rules that are not documented in comments.
- The test is strong for sampled cases but not exhaustive for the full immediate space.
- The same aliasing and unused-variable readability issues present in sibling files also apply here.

## Test/Build Signals
- Build success confirms compiler support for the full immediate narrowing logical shift family, including `d_q`.
- Runtime assertion success indicates correct interaction between zero-fill shifting, narrowing, and output packing.
- Since each assertion is tied to a distinct source line and immediate value, the file provides useful regression fingerprints for backend or intrinsic-mapping bugs.
