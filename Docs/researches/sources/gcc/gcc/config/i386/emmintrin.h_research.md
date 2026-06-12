# Research: sources/gcc/gcc/config/i386/emmintrin.h

## Purpose
This header exposes GCC's SSE2 intrinsic surface for x86 targets. It defines the core SSE2 vector typedefs (`__m128d`, `__m128i`, unaligned aliases) and maps Intel/Microsoft intrinsic names onto GCC vector operations and `__builtin_ia32_*` hooks. It is one of the foundational public headers used by user code through `<emmintrin.h>`, `<immintrin.h>`, and transitive x86 intrinsic includes.

## Important APIs/data structures
- Vector/data typedefs: `__v2df`, `__v2di`, `__v4si`, `__v8hi`, `__v16qi`, `__m128d`, `__m128i`, plus `_u` unaligned forms.
- Construction/load/store APIs such as `_mm_set_*`, `_mm_load*`, `_mm_store*`, `_mm_setzero_*`, `_mm_undefined_*`.
- Arithmetic/comparison/logical APIs for packed/scalar doubles and integer vectors such as `_mm_add_pd`, `_mm_cmp_sd`, `_mm_add_epi16`, `_mm_cmpeq_epi8`.
- Conversion/shuffle/control APIs such as `_mm_cvt*`, `_mm_shuffle_pd`, `_mm_shuffle_epi32`, `_mm_extract_epi16`, `_mm_insert_epi16`.
- Memory-ordering/cache APIs such as `_mm_stream_*`, `_mm_clflush`, `_mm_lfence`, `_mm_mfence`.

## Control flow
The file is entirely compile-time and inline-expansion driven:
1. Include guard and inclusion of `xmmintrin.h`.
2. If `__SSE2__` is not already enabled, it temporarily pushes GCC target options and enables `sse2`.
3. It declares vector aliases and then a long sequence of inline wrappers.
4. Wrappers choose between plain vector operators and target builtins depending on instruction semantics.
5. For immediates such as shuffle/select operands, `__OPTIMIZE__` paths use inline functions while non-optimized builds fall back to macros to preserve constant-expression requirements.
6. The file restores the previous target state with `#pragma GCC pop_options`.

## Dependencies
- Direct dependency on `xmmintrin.h` for SSE baseline types and earlier intrinsics.
- Heavy dependence on GCC internal vector extensions and `__builtin_ia32_*` builtins.
- Some APIs are gated on `__x86_64__` for 64-bit scalar conversions/moves.
- Uses GCC diagnostics pragmas for the `_mm_undefined_*` helpers.

## Integration points
- Public front door for user C/C++ code that includes SSE2 intrinsics.
- Must stay ABI-compatible with Intel intrinsic naming and existing mangling assumptions.
- Coupled to builtin type declarations generated elsewhere (`i386-builtin-types.def`) because frontend builtin signatures must match header-visible types.

## Risks
- Type and aliasing definitions are ABI-sensitive; changing typedef spelling can change mangling or overload resolution.
- Immediate-operand intrinsics rely on compile-time constants; incorrect macro/function split would break valid callers.
- Aligned vs unaligned load/store APIs encode correctness assumptions that callers can violate at runtime.
- This header is large and repetitive, so behavioral drift between similar wrappers is an easy maintenance hazard.

## Test/build signals
- Header-only: build success comes from successful inclusion and compilation of intrinsic callers.
- Relevant signals are x86 intrinsic tests that verify overloads, immediates, codegen, and ABI compatibility.
- The `#error`/feature-gating pattern also provides compile-time validation that inclusion order and target enabling remain correct.
