# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-11.c

## Purpose
This runtime SSE2 regression checks correct scalar load/store and element-extract behavior for XMM values under optimization.

## Important APIs/Data Structures
The key APIs are `_mm_load_sd`, `_mm_store_sd`, and `__builtin_ia32_vec_ext_v4sf`. Functions `foo` and `bar` exercise double and float scalar movement respectively.

## Control Flow
`foo` copies `x` scalar doubles from `z` to `y` using a loop with SSE2 scalar load/store intrinsics. `bar` performs four loops, each constructing a vector literal with the source value in one lane and extracting that lane back to a scalar float. `sse2_test` initializes arrays, runs both functions, and aborts if the destination arrays do not contain the expected copied values.

## Dependencies
It depends on `sse2-check.h`, `<emmintrin.h>`, and runtime SSE2 support.

## Integration Points
This test covers both explicit intrinsic-based scalar moves and builtin vector-element extraction from constructed XMM values.

## Risks
The repeated loop structure is intentionally redundant to test all four lane indices, so it is broader than a minimal copy test but still only exercises one source value. The test is semantic rather than assembly-oriented.

## Test/Build Signals
Success is host-gated runtime completion with all copied doubles equal to `2` and all copied floats equal to `4`.
