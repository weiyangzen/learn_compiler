# Research: sources/gcc/gcc/config/i386/sm3intrin.h

## Purpose
This header provides GCC wrappers for the x86 SM3 cryptographic instructions. It exposes the message expansion and round operations as `__m128i` intrinsics under the main x86 intrinsic umbrella.

## Important APIs/Data Structures
The exported APIs are `_mm_sm3msg1_epi32`, `_mm_sm3msg2_epi32`, and `_mm_sm3rnds2_epi32`. All use `__m128i` arguments and results, and map directly to `__builtin_ia32_vsm3msg1`, `__builtin_ia32_vsm3msg2`, and `__builtin_ia32_vsm3rnds2`.

## Control Flow
The only logic is compile-time gating. The header rejects direct inclusion outside `<immintrin.h>`, conditionally pushes `target("sm3")`, and switches between an inline definition and a macro definition for `_mm_sm3rnds2_epi32` so its immediate operand can still compile without `__OPTIMIZE__`.

## Dependencies
The file depends on `<immintrin.h>`, GCC's x86 vector typedefs, and the SM3 backend builtins. It also relies on `__OPTIMIZE__` for the immediate-operand wrapper strategy.

## Integration Points
`sources/gcc/gcc/config/i386/immintrin.h` includes this header. The wrappers are therefore part of the standard x86 intrinsic surface exposed by GCC for cryptographic acceleration.

## Risks
As with similar intrinsic headers, there is no runtime dispatch or operand validation. The round intrinsic requires an immediate lane selector, so misuse tends to show up as compile failures or unexpected builtin usage rather than safer type-checked behavior.

## Test/Build Signals
The header's direct-include guard, `sm3` target push/pop, and dual inline/macro definition pattern are the main build signals. Meaningful validation depends on tests that compile with and without optimization and on backend tests proving the builtins lower to SM3 instructions.
