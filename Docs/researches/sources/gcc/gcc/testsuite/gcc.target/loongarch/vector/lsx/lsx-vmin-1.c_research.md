# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vmin-1.c

## Purpose
This file tests signed LSX vector minimum operations for byte, halfword, word, and doubleword lanes. It is the signed mirror of the max tests and ensures the backend chooses the smaller signed lane value for each element. It contains 46 assertions across 433 lines, making it one of the most extensive files in this group.

## Important APIs/Data Structures
- `__m128i`
- `__lsx_vmin_b`
- `__lsx_vmin_h`
- `__lsx_vmin_w`
- `__lsx_vmin_d`
- `ASSERTEQ_64`

The test data includes many negative-looking bit patterns, which is useful for distinguishing signed min behavior from unsigned min.

## Control Flow
The file is organized by element width and uses the standard setup-call-assert template. It begins with signed byte minima, then halfword minima, then word minima, then doubleword minima. The higher case count suggests broader pattern sampling than some sibling tests, with many zero/nonzero and all-ones combinations.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration Points
This source integrates into the GCC LoongArch testsuite as a runtime oracle for signed per-lane minimum instructions. It validates intrinsic declarations, signed comparison lowering, and the shared assertion harness in one path.

## Risks
- Like the max tests, correctness is encoded entirely in hand-maintained expected literals.
- The heavy repetition makes accidental copy-paste of expected vectors a realistic maintenance issue.
- The exact semantics are not commented in the file, so future maintainers rely on naming conventions and cross-file symmetry.

## Test/Build Signals
- Strong compile signal for signed min intrinsic availability.
- Strong runtime signal for signed less-than selection across four widths.
- Strong differential signal when compared with `lsx-vmin-2.c`, because signed and unsigned minima diverge noticeably on high-bit-set inputs.
