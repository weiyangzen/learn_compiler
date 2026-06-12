# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvhaddw-1.c

## Purpose
This file validates signed LASX horizontal-add-and-widen intrinsics. It steps through widening from bytes to halfwords, halfwords to words, words to doublewords, and doublewords to quadword-sized results, using signed interpretation throughout and checking that adjacent-lane horizontal addition and sign extension interact correctly.

## Important APIs/Data Structures
- `__lasx_xvhaddw_h_b`: horizontal add signed bytes into widened halfwords.
- `__lasx_xvhaddw_w_h`: horizontal add signed halfwords into widened words.
- `__lasx_xvhaddw_d_w`: horizontal add signed words into widened doublewords.
- `__lasx_xvhaddw_q_d`: horizontal add signed doublewords into widened quadword-form results.
- The file uses `__m256i` for both operands and expected outputs because all stages are integer vector operations.
- Input and expected vectors are initialized through direct 64-bit stores into vector slots, effectively treating the vectors as raw packed lane storage.

## Control Flow
`main` runs as a sequence of isolated cases grouped by intrinsic family. It begins with many `h_b` examples, then advances to `w_h`, then `d_w`, and finally `q_d`. Each case rewrites both operands and the expected result, calls a single intrinsic, and validates immediately. There is no control abstraction beyond this repeated pattern.

## Dependencies
- `lasxintrin.h` provides the signed horizontal-add intrinsics and the `__m256i` type.
- `../simd_correctness_check.h` supplies `ASSERTEQ_64` for result verification.
- The compile options request LASX support and disable strict-aliasing assumptions so the raw vector stores remain valid for the harness.

## Integration Points
- The file is part of the GCC LoongArch LASX testsuite and directly exercises builtin expansion for widening horizontal integer operations.
- Because it advances across multiple element widths, it implicitly checks that GCC selects the correct instruction family for each suffix and preserves signed extension between stages.
- The operand pairs mix zeros, all-ones patterns, positive constants, and mixed-sign values, so failures can reveal either arithmetic or sign-extension mistakes in backend lowering.

## Risks
- The distinction between horizontal addition and ordinary elementwise addition is not documented in comments; readers must infer it from the expected packed outputs.
- The quadword-form cases are especially opaque because expected values are still stored as 64-bit chunks, hiding the conceptual widening stage.
- The test depends on manual hexadecimal expectations, which are brittle when lane ordering assumptions change.
- Repetition without helpers keeps the file simple for the compiler but increases the chance of unnoticed copy-paste inconsistencies.

## Test/Build Signals
- Compile-time signal: GCC must parse and lower four signed `xvhaddw` intrinsic families under LASX.
- Runtime signal: each call is checked with `ASSERTEQ_64`, so mismatches are localized to the source line that set up the failing case.
- Coverage signal: the file spans the signed widening chain from byte inputs through the `q_d` form, giving breadth across element-width transitions rather than depth in a single width.
