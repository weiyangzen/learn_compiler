# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vssrlrni.c

## Purpose
This file validates the immediate-form LSX narrowing shift instructions in the `__lsx_vssrlrni_*` family. Compared with `lsx-vssrlrn.c`, it focuses on constant shift amounts encoded directly in the intrinsic calls.

## Important APIs/Data Structures
The file uses `__m128i` vectors plus `ASSERTEQ_64` from `../simd_correctness_check.h`. The tested intrinsics include `__lsx_vssrlrni_b_h`, `__lsx_vssrlrni_bu_h`, `__lsx_vssrlrni_h_w`, `__lsx_vssrlrni_hu_w`, `__lsx_vssrlrni_w_d`, `__lsx_vssrlrni_wu_d`, `__lsx_vssrlrni_d_q`, and `__lsx_vssrlrni_du_q`; it also uses `__lsx_vpickve2gr_bu` once to extract a scalar lane.

## Control Flow
`main` walks through a long list of independent test vectors. Each block initializes inputs, calls one intrinsic with a fixed immediate, and compares the produced vector to a literal reference value.

## Dependencies
The file depends on `<lsxintrin.h>` for the intrinsic interfaces and on `../simd_correctness_check.h` for assertions. The compile options again force `-mlsx` and disable strict-aliasing assumptions because the test initializes vectors through casted pointers.

## Integration Points
This report sits on the LoongArch LSX intrinsic path that maps C builtins to instruction encodings with immediate operands. The lane-extract use adds a small scalar-side check that the compiler still materializes vector state correctly.

## Risks
Immediate-form bugs can be encoding-specific, so the hand-picked constants matter; if a future regression affects only untested immediates, this file will not catch it. The heavy cast-based setup also assumes stable object representation for `__m128i`.

## Test/Build Signals
The test is gated only by `dg-options "-mlsx -w -fno-strict-aliasing"`. A good build compiles and runs the self-checking `main` without triggering any assertion failure.
