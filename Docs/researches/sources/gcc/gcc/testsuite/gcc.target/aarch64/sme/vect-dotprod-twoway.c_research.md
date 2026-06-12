# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/vect-dotprod-twoway.c

## Purpose
This file is a tree-vectorizer/codegen regression test for SME2 dot-product formation on simple reduction loops. It checks that unsigned and signed 16-bit self-multiply accumulations are recognized and lowered to repeated `udot` and `sdot` instructions in streaming mode rather than staying scalar.

## Important APIs/Data Structures
- The two user-visible entry points are `udot2, sdot2`.
- The loops operate on plain C scalar types (`uint16_t`, `int16_t`, `uint32_t`, `int32_t`) rather than ACLE intrinsics, so the interesting API is GCC's vectorizer rather than the Arm header surface.
- `__arm_streaming` and `#pragma GCC target "+sme2"` force the loops into the SME2-capable streaming compilation mode.

## Control Flow
Both functions are single counted loops that accumulate `data[i] * data[i]` into a scalar sum. The test relies on the compiler to transform that straightforward reduction into vector predicate loops and then counts the resulting `udot`, `sdot`, and `whilelo` instructions with `scan-assembler-times`.

## Dependencies
- Includes `<stdint.h>` only; there is no helper header or macro harness.
- The `dg-additional-options` line enables `-O2 -ftree-vectorize -mtune=generic-armv9-a`, which is essential to trigger the transformation.

## Integration Points
This integrates frontend attributes, loop vectorization, SME2 instruction selection, and final assembly emission. It is valuable because it covers an optimizer-driven path instead of direct intrinsic lowering.

## Risks
The scan counts prove a specific optimization shape, not numeric behavior. Backend changes that still generate correct code but alter instruction counts or loop partitioning can break the test, while scalar fallbacks outside the matched pattern would only be caught indirectly by the missing count expectations.

## Test/Build Signals
- Target pragmas present: `#pragma GCC target "+sme2"`.
- Includes: `stdint.h`.
- Asm scan directives: 3 `scan-assembler`, 3 `scan-assembler-times`.
- Build-shaping options are embedded in the source via `/* { dg-additional-options "-O2 -ftree-vectorize -mtune=generic-armv9-a" } */`.
