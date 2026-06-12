# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvseq.c

## Purpose
This file tests LASX vector equality comparisons between two vector operands. It verifies `__lasx_xvseq_b`, `__lasx_xvseq_h`, `__lasx_xvseq_w`, and `__lasx_xvseq_d`, ensuring that matching lanes produce all-ones masks and non-matching lanes produce zero masks at the element width being compared.

## Important APIs/Data Structures
- `__m256i`: the vector type used for both source operands and result masks.
- `__lasx_xvseq_b/h/w/d(lhs, rhs)`: equality-compare intrinsics across four element widths.
- `ASSERTEQ_64(__LINE__, expected, actual)`: harness macro comparing the final mask vectors.

The result vectors are not arithmetic values; they are boolean masks encoded as all zeros or all ones per lane, then viewed through 64-bit chunks.

## Control Flow
The file is a long list of independent comparisons. Each case:
1. Writes two source vectors.
2. Writes the expected equality mask vector.
3. Invokes one `__lasx_xvseq_*` intrinsic.
4. Asserts exact mask equality.

The cases mix full matches, full mismatches, and partial matches. Because the file tests byte, halfword, word, and doubleword comparisons, a single pair of 64-bit chunks can yield different mask patterns depending on the intrinsic variant being used.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu directive `-mlasx -w -fno-strict-aliasing`

The file depends on GCC preserving element width semantics when lowering equality operations to LASX compare instructions.

## Integration Points
- LASX compare builtin definitions in GCC.
- Backend generation of vector compare-equal instructions and result masks.
- The common SIMD correctness harness that makes mask mismatches easy to localize.

This source is a basic functional test that other boolean-mask-producing vector operations can be compared against conceptually.

## Risks
- Mask expectations are handwritten and can be subtle when byte-level and wider-lane interpretations overlap inside the same 64-bit chunk.
- The file checks concrete examples only; it does not systematically enumerate all lane combinations.
- Any change in expected canonical mask representation would require synchronized harness and test updates.

## Test/Build Signals
- Success: all compare-equal masks match the literals and the process returns `0`.
- Failure: the harness reports the exact line where a mask mismatch occurred.
- Build signal: frontend or backend issues with LASX compare intrinsics surface either as compile errors or incorrect runtime masks.
