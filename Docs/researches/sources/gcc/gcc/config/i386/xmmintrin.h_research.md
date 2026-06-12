# Research: sources/gcc/gcc/config/i386/xmmintrin.h

## Purpose
This header implements GCC's SSE intrinsic interface. It defines the canonical `__m128` types, MXCSR constants, compare predicates, and a large family of inline wrappers and macros for scalar/packed single-precision operations and related MMX/SSE utilities.

## Important APIs/Data Structures
- Core types: `__m128`, `__m128_u`, `__x86_float_u`, and internal `__v4sf`.
- Control constants: `enum _mm_hint`, `_MM_SHUFFLE`, MXCSR masks/rounding flags, and `_CMP_*` predicates.
- API surface includes approximately 157 inline functions, covering arithmetic, comparisons, conversions, shuffles/unpacks, loads/stores, movemask, CSR access, cache control, streaming stores, and `_mm_pause`.
- The file also bridges MMX-era helpers through `mmintrin.h` and memory-allocation support through `mm_malloc.h`.

## Control Flow
The header first exposes types and constants, then conditionally enables `target("sse")` if the current TU lacks SSE. Individual intrinsics are almost all thin wrappers around vector expressions or `__builtin_ia32_*` entry points. Immediate-sensitive operations use either inline functions or macro fallbacks depending on `__OPTIMIZE__`.

## Dependencies
It depends on GCC vector extensions, MMX type definitions, SSE builtins, and target-feature pragmas. Many APIs assume the frontend and backend agree on the exact mapping between public intrinsic names and builtin operations.

## Integration Points
This is a foundational public header included transitively by `immintrin.h` and `x86intrin.h`. User code, system headers, and GCC's x86 builtin implementation all meet here, so type layout, aliasing attributes, and target-option handling are part of the ABI surface.

## Risks
The file is large and API-sensitive. Risks include target-option leakage, mis-specified builtin mappings, immediate-operand handling differences between optimized and non-optimized builds, and ABI breakage if `__m128` typing or alignment rules change. Because it mixes SSE and MMX-era helpers, inclusion-order and type-compatibility regressions are also possible.

## Test/Build Signals
There is no local runtime test scaffold. Strong signals are successful compilation of SSE intrinsic users, correct emission of `__builtin_ia32_*` calls, and stable codegen/ABI for load-store, CSR, conversion, and shuffle operations under both optimized and non-optimized builds.
