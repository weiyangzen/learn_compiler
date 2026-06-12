# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsubwev-1.c

## Purpose
This file tests signed widening subtraction on even-numbered lanes. It checks that LSX widens the source elements before subtraction and uses only the even lane positions from each input vector.

## Important APIs/Data Structures
The test uses `__m128i` values and `ASSERTEQ_64`. The intrinsic family covered is `__lsx_vsubwev_h_b`, `__lsx_vsubwev_w_h`, `__lsx_vsubwev_d_w`, and `__lsx_vsubwev_q_d`.

## Control Flow
`main` is organized as a long run of literal test cases. For each case it initializes operand vectors, invokes one widening-even subtraction intrinsic, and verifies the widened result vector against a fixed reference.

## Dependencies
The file depends on `<lsxintrin.h>` for LSX builtin declarations and on `../simd_correctness_check.h` for comparisons. The build settings are `-mlsx -w -fno-strict-aliasing`.

## Integration Points
This is a backend correctness test for the LSX widening arithmetic pipeline. Because widening operations often have separate patterns from narrow arithmetic, this file helps pin down mode transitions and lane selection behavior.

## Risks
Even-lane selection bugs can be subtle if the odd lanes happen to mirror the even-lane data, so the literal patterns need to stay intentionally uneven. The file still samples specific values rather than performing exhaustive enumeration.

## Test/Build Signals
The file provides no assembler pattern checks; its signal is semantic. A passing run is one where every `ASSERTEQ_64` check succeeds under LSX-enabled compilation.
