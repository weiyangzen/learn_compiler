# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vbitrevi.c

## Purpose
This file validates the immediate-form bit-toggle intrinsics, where each lane flips a fixed bit position selected by an immediate constant. It covers byte, halfword, word, and doubleword lane widths.

## Important APIs and Data Structures
- `__lsx_vbitrevi_b`
- `__lsx_vbitrevi_h`
- `__lsx_vbitrevi_w`
- `__lsx_vbitrevi_d`
- `__lsx_vpickve2gr_h` appears in the file's intrinsic inventory as auxiliary scaffolding, not as the main test target.
- `__m128i` vectors hold the data under transformation.
- `ASSERTEQ_64` checks every case.

## Control Flow
`main` runs through many immediate values and operand patterns. For each case, it initializes one vector, applies a `vbitrevi_*` intrinsic with a constant bit index, and compares against an expected literal. The cases include pure zero inputs that reveal the exact bit injected, all-one inputs that confirm the targeted bit is cleared by toggling, and mixed patterns where only specific lanes change. Coverage spans all supported widths and many representative immediates.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGNU options: `-mlsx -w -fno-strict-aliasing`

## Integration Points
This file sits in GCC's LoongArch LSX runtime suite and checks immediate operand encoding together with per-lane bit numbering for toggle operations.

## Risks
- The semantic distinction from `vbitrev` with selector vectors is only obvious if the reader notices the immediate argument.
- The immediate space is sampled rather than exhaustively enumerated.
- The auxiliary extraction intrinsic adds some noise to the intrinsic inventory.

## Test/Build Signals
- Must compile with LSX support enabled.
- Runtime equality is the decisive signal.
- Zero-input cases are especially diagnostic because they expose the exact bit position being toggled.
