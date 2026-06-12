# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvslli.c

## Purpose
This file validates the immediate-count LASX left-shift intrinsics. It checks byte, halfword, word, and doubleword shifts where the count is encoded as a literal immediate rather than coming from a vector operand.

## Important APIs and data structures
- `__lasx_xvslli_b`, `__lasx_xvslli_h`, `__lasx_xvslli_w`, `__lasx_xvslli_d`: immediate shift-left intrinsics.
- `__m256i`: vector carrier for sources, outputs, and expected results.
- `ASSERTEQ_64(__LINE__, expected, actual)`: validation macro.

The immediate set is intentionally broad: it includes zero shifts, small shifts, width-sized-looking shifts such as `0x3f` on doublewords, and various intermediate values. That gives useful signal about immediate handling and lane truncation behavior.

## Control flow
The file uses the standard straight-line testsuite structure:
- encode a source vector;
- encode an expected shifted vector;
- call one immediate shift intrinsic with a literal count;
- compare the produced vector with `ASSERTEQ_64`.

Unlike `lasx-xvsll.c`, there is no second operand. The interesting control dimension is the literal shift amount itself. The file mixes width variants throughout the case list rather than fully grouping them.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- `dg-options "-mlasx -w -fno-strict-aliasing"`

Unused locals again indicate a shared source template or generator.

## Integration points
Within the GCC LoongArch LASX testsuite, this file acts as the immediate-shift regression source. It verifies:
- compile-time acceptance of immediate forms;
- correct lowering of immediate counts for each width;
- runtime production of the exact shifted bit patterns expected by the test author.

It is the natural companion to `lasx-xvsll.c`, which covers vector-supplied counts.

## Risks
- The architectural meaning of outlier immediates is not documented in the file; reviewers have to infer accepted ranges and masking from expected outputs.
- Mixed ordering of `b`, `h`, `w`, and `d` cases reduces readability.
- Literal expected vectors are precise but do not explain the per-lane math.
- This is still finite spot testing, not full immediate-space coverage.

## Test/build signals
- Positive signal: all four immediate shift width variants are present.
- Positive signal: immediates include edge-looking values such as `0x0`, `0xb`, `0x18`, `0x19`, and `0x3f`.
- Build signal: `-mlasx` shows target gating, while successful compilation also confirms the intrinsic prototypes accept these literals.
- Runtime signal: every case is guarded by `ASSERTEQ_64`, and success ends with `return 0`.
