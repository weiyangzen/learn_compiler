# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/vusdot-autovec.c

Observed source facts: functions/macros include `__attribute__` and `N, SIGNEDNESS_1, SIGNEDNESS_2, SIGNEDNESS_3, SIGNEDNESS_4`. Target/build context: dg-do compile ; dg-options "-O3 -march=armv8.2-a+i8mm+sve" .

## Purpose
This compile-only test checks that autovectorization recognizes a dot-product idiom over mixed-sign 8-bit inputs and lowers it to the AArch64 `usdot` instruction when `+i8mm+sve` is available.

## Important APIs/Data Structures
The source defines `N`, signedness-selection macros, and two `noipa` functions `f` and `g`. Each function consumes `restrict` byte pointers, widens loaded bytes to `int`, multiplies them into a signed `short`, and accumulates into an unsigned `int` result parameter.

## Control Flow
`f` and `g` each run a simple counted loop from 0 to `N - 1`, load a pair of elements, compute the signed product, add it to `res`, and return the accumulator. The only observable outcome is the final assembly scan that requires exactly two `usdot` instructions, one for each function.

## Dependencies
The test depends on GCC AArch64 code generation with `-march=armv8.2-a+i8mm+sve`. It does not include helper headers and is intentionally self-contained apart from the dejagnu harness.

## Integration Points
This file probes pattern recognition in the vectorizer and later instruction selection for dot-product-capable SVE targets. The swapped argument order between `f` and `g` checks that operand permutation still maps to the same backend idiom.

## Risks
The pattern is sensitive to signedness propagation, widening rules, and reassociation. A change in scalar expansion, alias analysis, or the dot-product recognizer can make the loop vectorize but miss `usdot`, or produce a semantically different signed multiply-accumulate sequence.

## Test/Build Signals
- `dg-do compile `
