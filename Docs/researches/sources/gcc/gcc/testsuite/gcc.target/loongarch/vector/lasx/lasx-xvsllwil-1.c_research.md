# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsllwil-1.c

## Purpose
This source tests the LASX widening left-shift-immediate family. It covers widening from byte to halfword, halfword to word, and word to doubleword while applying an immediate left shift after widening.

## Important APIs and data structures
- `__lasx_xvsllwil_h_b`: widen byte lanes to halfwords, then shift left by an immediate.
- `__lasx_xvsllwil_w_h`: widen halfword lanes to words, then shift left by an immediate.
- `__lasx_xvsllwil_d_w`: widen word lanes to doublewords, then shift left by an immediate.
- `__m256i`: holds packed input vectors and widened expected outputs.
- `ASSERTEQ_64(__LINE__, expected, actual)`: used for every case.

From the expected results, sign extension appears to matter before shifting, especially in cases starting from `0xff`, `0xffff`, or other high-bit-set source lanes. That is an inference from the encoded outputs and is central to what this file is validating.

## Control flow
`main()` is a flat progression of widening-shift cases:
- set `__m256i_op0` to packed narrow-lane data;
- set `__m256i_result` to the widened and shifted expected vector;
- call one `__lasx_xvsllwil_*` intrinsic with a literal shift amount;
- validate using `ASSERTEQ_64`.

The cases are grouped by widening stage:
- first `h_b`;
- then `w_h`;
- then `d_w`.

This grouping makes the file easier to read than some of the sibling tests because it mirrors the widening hierarchy.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- `dg-options "-mlasx -w -fno-strict-aliasing"`

As elsewhere, there are unused template locals unrelated to the executed test logic.

## Integration points
This file integrates into the GCC LoongArch LASX tests as the widening-shift-immediate regression. It is important because widening operations exercise more than simple bit motion:
- source lane extraction must happen at the narrower width;
- signed widening behavior must be correct;
- the widened value must then be shifted by the literal amount.

That makes this file a useful bridge between pure shift tests and pure extension/widening behavior.

## Risks
- The file depends on readers recognizing widening-and-sign-extension behavior from raw hexadecimal outputs; there are no helper names describing lane intent.
- Only the `_1` slice is present here, so coverage may be partitioned across additional sibling files not included in this work item.
- The narrowing source layout and widened destination layout are packed into the same `__m256i` type, which is efficient for the harness but conceptually dense.
- Immediate boundary behavior is sampled, not exhaustively documented.

## Test/build signals
- Positive signal: all three widening stages `h_b`, `w_h`, and `d_w` are covered.
- Positive signal: many cases use negative-looking narrow values, giving useful sign-extension coverage.
- Build signal: LASX is explicitly required through `-mlasx`.
- Runtime signal: the file is fully assertion-driven and returns `0` only after all widening-shift cases succeed.
