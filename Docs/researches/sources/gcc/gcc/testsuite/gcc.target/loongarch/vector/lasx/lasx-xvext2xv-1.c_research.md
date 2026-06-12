# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvext2xv-1.c

## Purpose
This file tests signed LASX widening/extraction intrinsics that expand smaller integer lanes into wider signed lanes. The exercised family is `__lasx_vext2xv_h_b`, `__lasx_vext2xv_w_b`, `__lasx_vext2xv_d_b`, `__lasx_vext2xv_w_h`, `__lasx_vext2xv_d_h`, and `__lasx_vext2xv_d_w`.

## Important APIs/Data Structures
- The `__lasx_vext2xv_*` intrinsics each take one `__m256i` input and produce a widened `__m256i` result.
- `__m256i` is the only vector type used in the executed logic.
- `ASSERTEQ_64` is used after every intrinsic call to compare the widened result to an exact expected vector.
- The expected outputs show sign extension behavior for negative byte, halfword, and word patterns.

## Control Flow
- `main` is a straight-line sequence of independent widening checks.
- The file progresses from byte-to-halfword/word/doubleword cases into halfword-to-word/doubleword cases and then word-to-doubleword cases.
- Each case writes the source vector and expected widened vector as four 64-bit chunks, calls one intrinsic, and asserts equality immediately.
- Multiple all-zero cases are included, along with signed edge values such as `0xff`, `0xf0`, `0xffff`, and negative-looking wider patterns.

## Dependencies
- DejaGnu options: `-mlasx -w -fno-strict-aliasing`.
- `<lasxintrin.h>` for intrinsic declarations.
- `../simd_correctness_check.h` for `ASSERTEQ_64`.

## Integration Points
- Validates GCC’s handling of signed widening/extraction builtins for LASX.
- Covers several element-size transitions in one file, so it acts as a compact integration point for the signed `vext2xv` family.
- The test’s expected vectors document how lane sign bits are propagated during widening.

## Risks
- The precise lane selection policy is implicit in the expected values rather than documented in comments, so future readers must infer semantics from the cases.
- The file does not check assembly output; it validates observable results only.
- The aliasing-based initialization strategy depends on the local compile flag to remain safe under optimization.

## Test/Build Signals
- `-mlasx` is the principal build gate.
- A passing run returns `0` after all `ASSERTEQ_64` checks succeed.
- The lack of loops or conditionals keeps failures highly local: a mismatch points directly at a specific line/case.
