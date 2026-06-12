# Research: sources/gcc/gcc/config/i386/avx10_2copyintrin.h

## Purpose

`avx10_2copyintrin.h` is a very small utility header that adds two lane-copy helpers for integer vectors. Unlike the larger AVX10.2 headers, it does not expose a wide builtin family or temporary target enabling logic. Its purpose is simply to provide `_mm_move_epi32` and `_mm_move_epi16`, each of which extracts the low lane from a `__m128i` input and places that value into the low lane of a freshly zeroed `__m128i` result.

## Important APIs/Data Structures

The only data structure involved is `__m128i`. The two public APIs are `_mm_move_epi32`, which returns a vector whose lowest 32-bit lane comes from the source and whose other lanes are zero, and `_mm_move_epi16`, which performs the analogous operation for the lowest 16-bit lane. Internally, both functions use GNU vector subscripting on `(__v4si)__A` or `(__v8hi)__A` to read lane zero, then rebuild a result with `_mm_set_epi32` or `_mm_set_epi16`.

## Control Flow

Control flow is minimal. The file rejects direct inclusion outside `<immintrin.h>`, declares the two inline functions, and ends. Each function is purely combinational: read the first lane from the input vector, call a constructor intrinsic with zeros in every other position, and return the resulting vector. There is no masking, no immediate control, and no target push/pop logic.

## Dependencies

The header depends on `<immintrin.h>` for the `__m128i` type and the `_mm_set_epi32` and `_mm_set_epi16` constructors. It also relies on GNU vector type aliases such as `__v4si` and `__v8hi` being available so the low lane can be addressed with array syntax.

## Integration Points

The header integrates into the intrinsic ecosystem as a convenience layer rather than as a backend feature binding. It composes existing vector types and constructor intrinsics instead of forwarding to dedicated `__builtin_ia32_*` operations. That means its behavior is mostly defined by the frontend type system and inliner rather than by a specialized AVX10.2 instruction selection path.

## Risks

The main risk is misunderstanding the semantics implied by the name. These are not general shuffle or masked-move operations; they always select lane zero and they always zero every other lane. Because the implementation uses vector subscripting and constructor intrinsics instead of a dedicated builtin, any portability issue would come from compiler support for those frontend mechanisms rather than from AVX10.2 hardware support. There is also no explicit target gating, so the file name’s AVX10.2 branding does not correspond to any feature check inside the header itself.

## Test/Build Signals

The useful signals are simple compile and codegen checks. The functions should compile whenever `<immintrin.h>` exposes the required vector types and constructors, and they should preserve exact zeroing semantics for all nonzero lanes. Because there is no `__OPTIMIZE__` split, no masks, and no explicit builtin mapping, the main validation is that both helpers remain inlineable and that their lane ordering matches the constructor argument order used in the implementation.
