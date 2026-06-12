# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvmin-2.c

## Purpose
This file validates unsigned LASX vector minimum intrinsics. It ensures each lane is compared using unsigned ordering for byte, halfword, word, and doubleword elements.

## Important APIs/Data Structures
- `__m256i` is used for both inputs and expected outputs.
- `__lasx_xvmin_bu`, `__lasx_xvmin_hu`, `__lasx_xvmin_wu`, and `__lasx_xvmin_du` are the unsigned min builtins being exercised.
- `ASSERTEQ_64` performs the runtime vector comparison and failure reporting.

## Control Flow
- `main` contains a straight-line sequence of independent case blocks.
- Each block writes packed constants into `op0`, `op1`, and `result`, invokes one unsigned min intrinsic, and checks the output.
- The file is grouped by unsigned width family: bytes, halfwords, words, then doublewords.
- High-bit-set operands are common, because they distinguish unsigned minima from signed minima and are therefore useful backend regression probes.

## Dependencies
- `lasxintrin.h` provides the unsigned min intrinsics and LASX types.
- `simd_correctness_check.h` provides the `ASSERTEQ_64` helper.
- The DejaGnu options enable LASX and tolerate the low-level store-through-cast setup pattern.

## Integration Points
- This test integrates into GCC's LoongArch target regression suite as the unsigned counterpart to `lasx-xvmin-1.c`.
- It checks builtin expansion and backend semantics for unsigned comparison modes across all supported integer lane widths.
- In combination with the max and immediate variants, it helps cover a broad cross-section of LASX comparison intrinsics.

## Risks
- The source is long and repetitive, increasing the chance of copy/paste mistakes in expected literals.
- The use of packed 64-bit constants obscures the per-lane unsigned reasoning unless the reader manually unpacks bytes or halfwords.
- The test does not inspect generated assembly or stress non-constant inputs, so it is narrower than a full codegen audit.

## Test/Build Signals
- Successful execution indicates the compiler preserved unsigned lane ordering for the tested min intrinsics.
- Failing assertions point to the specific source line containing the bad case.
- Compiler errors would reveal missing LASX support, signature mismatches, or target-option regressions.
