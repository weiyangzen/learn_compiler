# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vmaxi-1.c

## Purpose
This file tests signed vector maximum-with-immediate intrinsics. Instead of comparing two vectors, each intrinsic compares every lane of one vector against a small immediate constant and returns the signed maximum per lane. The file has 37 assertions over 278 lines.

## Important APIs/Data Structures
- `__m128i`
- `__lsx_vmaxi_b`
- `__lsx_vmaxi_h`
- `__lsx_vmaxi_w`
- `__lsx_vmaxi_d`
- `ASSERTEQ_64`

The immediates include both positive and negative values, which is important evidence that the file is exercising signed immediate semantics, not just data-lane width coverage.

## Control Flow
The function is linear. For each case:
1. load one input vector and one expected result,
2. call a `vmaxi_*` intrinsic with a literal immediate,
3. compare actual and expected vectors.

The grouping is by lane width from byte to doubleword. Within each group, the immediate values vary across negative, zero, and positive examples to probe encoding limits and signed comparisons.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

Because immediates are baked into the intrinsic syntax, this file depends on both parser-level intrinsic support and backend immediate encoding rules.

## Integration Points
This source ties together:
- LSX immediate-form intrinsic declarations,
- compiler constant handling for the immediate operand,
- backend lowering for lane-wise signed max against immediates,
- runtime result checking through the shared SIMD harness.

## Risks
- The immediate range is only sampled, not systematically swept.
- Because immediates are part of the call syntax, a prototype or constraint change could break compilation in a different way than non-immediate tests.
- The file uses no helper abstraction, so reviewing immediate/result correspondence is manual.

## Test/Build Signals
- Build signal: verifies the compiler accepts signed immediate-form LSX max intrinsics.
- Runtime signal: checks lane-wise max selection against literal constants across all four widths.
- Diagnostic value: failures can distinguish backend immediate handling bugs from general vector max bugs covered by the non-immediate files.
