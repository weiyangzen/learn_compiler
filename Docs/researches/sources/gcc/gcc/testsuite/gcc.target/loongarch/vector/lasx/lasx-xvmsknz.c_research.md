# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvmsknz.c

## Purpose
This file checks the LASX byte-lane nonzero mask intrinsic. Its role is to confirm that `__lasx_xvmsknz_b` marks every nonzero byte lane in the expected packed mask format and leaves zero bytes unmarked.

## Important APIs/Data Structures
- `__m256i` vectors for operand, output, and expected result.
- `__lasx_xvmsknz_b`: the only intrinsic actually tested.
- `ASSERTEQ_64(__LINE__, expected, actual)`: shared assertion macro.
- Operand patterns are assembled by writing 64-bit words directly into vector storage, creating sparse and dense nonzero byte distributions.

## Control Flow
- `main` consists of 13 sequential test cases.
- Each case sets `__m256i_op0` and `__m256i_result`, invokes `__lasx_xvmsknz_b`, and compares the generated mask.
- The case set covers:
  - all-zero input producing a zero mask,
  - regular repeated nonzero patterns producing alternating mask bits,
  - sparse mixed values that exercise irregular mask packing.
- The function returns `0` after the last comparison.

## Dependencies
- `../simd_correctness_check.h` for the vector comparison macro.
- `<lasxintrin.h>` for the LASX intrinsic declaration.
- The DejaGnu compile directive enables LASX and disables strict aliasing assumptions required by the direct-memory setup pattern.

## Integration Points
- Part of the LoongArch LASX testsuite’s mask-operation coverage.
- Uses the same harness contract as adjacent tests, so failures are uniform with arithmetic and comparison-mask regressions.
- Complements `lasx-xvmskgez.c` and `lasx-xvmskltz.c` by validating nonzero detection instead of sign-based classification.

## Risks
- Only the byte form is tested here; if other width-specific nonzero mask forms exist, they are outside this file’s scope.
- The test does not assert any scalarized interpretation of the mask, only the raw 256-bit vector representation.
- Boilerplate unused locals could distract maintainers from the actual single-intrinsic focus.

## Test/Build Signals
- Build signal: successful compilation confirms availability of the LASX nonzero-mask builtin.
- Runtime signal: assertion failures reveal incorrect mask bit generation or packing for nonzero byte lanes.
- Coverage signal: this is a targeted byte-mask regression, not a general comparison or arithmetic test.
