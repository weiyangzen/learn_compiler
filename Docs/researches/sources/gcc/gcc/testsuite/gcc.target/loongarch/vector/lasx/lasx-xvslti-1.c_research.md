# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvslti-1.c

## Purpose
This source validates signed vector less-than-immediate LASX intrinsics. Instead of comparing two vectors, it compares each signed lane against an encoded immediate and checks the resulting per-lane boolean mask.

## Important APIs/Data Structures
- `__m256i`: vector operand, expected mask, and actual result storage.
- `__lasx_xvslti_b(__m256i, imm)`: signed byte less-than-immediate.
- `__lasx_xvslti_h(__m256i, imm)`: signed halfword less-than-immediate.
- `__lasx_xvslti_w(__m256i, imm)`: signed word less-than-immediate.
- `__lasx_xvslti_d(__m256i, imm)`: signed doubleword less-than-immediate.
- `ASSERTEQ_64(__LINE__, expected, actual)`: output checker.

## Control Flow
`main()` runs as a serial list of immediate-comparison test vectors. Each block:
1. Fills `__m256i_op0` with raw test data.
2. Fills `__m256i_result` with the mask expected from the immediate comparison.
3. Calls one of the `xvslti_*` intrinsics using a literal immediate, including negative immediates such as `-13`, `-14`, and `-15`.
4. Verifies the result with `ASSERTEQ_64`.

The file moves from byte tests into halfword, word, and doubleword forms and deliberately includes zero inputs, all-ones inputs, negative-looking lane patterns, and small positive thresholds.

## Dependencies
- `../simd_correctness_check.h` for assertion support.
- `<lasxintrin.h>` for the signed immediate-compare intrinsic declarations.
- The DejaGnu compile options enable LASX and permit the vector memory initialization technique used here.

## Integration Points
- Fits into the GCC testsuite as a runtime validation of immediate-operand compare lowering.
- Exercises the compiler's handling of literal immediates, including signed negative constants, across different lane widths.
- Shares the same comparison harness style as neighboring LASX functional tests, making failures consistent with the rest of the suite.

## Risks
- Immediate encoding edge cases are only sampled; the file does not exhaustively sweep the signed immediate range.
- Because expected masks are hard-coded, accidental misunderstanding of lane granularity is possible during maintenance.
- The unused local declarations are harmless but add noise when inspecting the file for the active test logic.

## Test/Build Signals
- Compile-time success confirms the compiler accepts signed immediate compare intrinsics with the provided literals.
- Runtime success means the compare-against-immediate semantics match the hard-coded masks.
- Mixed positive and negative immediates make this file a useful regression check for sign handling in immediate compare lowering.
