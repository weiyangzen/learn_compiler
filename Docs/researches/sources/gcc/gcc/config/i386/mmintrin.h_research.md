# Research: sources/gcc/gcc/config/i386/mmintrin.h

## Purpose
This is GCC’s core MMX intrinsic header. It defines the fundamental MMX vector types, unaligned variants, internal helper vector aliases, and a large set of inline operations that map MMX-style APIs to GCC builtins.

## Important APIs/Data Structures
The main data structures are the typedefs `__m64`, `__m32`, `__m16`, their unaligned `_u` variants, and internal vectors such as `__v2si`, `__v4hi`, `__v8qi`, `__v1di`, and `__v2sf`. Public APIs start with state-management and conversion helpers like `_mm_empty`, `_mm_cvtsi32_si64`, and `_mm_cvtsi64_si32`, then extend to packing, unpacking, arithmetic, comparisons, shifts, and many other MMX operations.

## Control Flow
Compile-time control first ensures MMX support is enabled, pushing a target scope if necessary. From there, the header is a long list of inline wrappers that forward directly to MMX builtins, with a few `__x86_64__` conditionals for 64-bit conversion helpers.

## Dependencies
It depends on GCC vector type support and x86 builtins such as `__builtin_ia32_packsswb`, `__builtin_ia32_punpckhwd`, and `__builtin_ia32_emms`. The x86-64 path may also require SSE-related target setup when `__MMX_WITH_SSE__` is active.

## Integration Points
This header is foundational for older x86 SIMD support. Later headers such as `mm3dnow.h` build on its types, and umbrella headers like `immintrin.h` include it near the start of the intrinsic stack.

## Risks
Because `__m64` is defined with `__may_alias__`, type and aliasing semantics are deliberate and must remain stable for compatibility. Any change to the base typedefs or conversion helpers can ripple into every higher-level legacy SIMD header.

## Test/Build Signals
Coverage should include compile tests for the core typedefs, aliasing-sensitive code, 32/64-bit conversion helpers, and representative arithmetic/packing intrinsics. MMX regression tests are still useful because many newer headers depend on these baseline definitions.
