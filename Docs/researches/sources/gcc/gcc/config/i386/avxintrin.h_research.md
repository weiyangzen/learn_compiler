# Research: sources/gcc/gcc/config/i386/avxintrin.h

## Purpose
This is GCC's main AVX intrinsic header. It defines the 256-bit vector types and a very large surface of Intel-compatible AVX APIs for arithmetic, comparisons, shuffles, loads/stores, conversions, casts, broadcasts, lane extraction/insertion, state-management instructions, and constructors.

## Important APIs/Data Structures
- Vector typedefs: `__m256`, `__m256d`, `__m256i` and unaligned `_u` variants
- Internal implementation types like `__v8sf`, `__v4df`, `__v8si`, `__v4di`
- Compare predicate macros `_CMP_*`
- Hundreds of intrinsics such as `_mm256_add_ps`, `_mm256_shuffle_ps`, `_mm256_extractf128_ps`, `_mm256_zeroupper`, `_mm256_set*`, and cast helpers

## Control Flow
The header first enables `avx` if needed, defines the foundational types, then exposes intrinsic wrappers. Simple operations use vector operators directly; instruction-specific operations call `__builtin_ia32_*`. For many immediate-operand instructions it selects inline functions under `__OPTIMIZE__` and macro fallbacks otherwise. Some higher-level helpers are composed from other intrinsics, especially constructors, zero-extension helpers, and paired load/store helpers.

## Dependencies
Requires `<immintrin.h>` plus earlier SSE headers for 128-bit types and helpers such as `_mm_loadu_ps` and `_mm_extract_epi32`. It also depends heavily on the i386 backend builtin catalog.

## Integration Points
This header underpins most x86 vectorized user code and many later feature headers. Frontend type definitions, builtin names, optimizer handling of immediate operands, and backend instruction selection all meet here.

## Risks
The surface area is large, so regressions can come from builtin renames, type aliasing mistakes, immediate-operand handling, or subtle helper composition bugs. Undefined-value constructors like `_mm256_undefined_*` are intentionally non-deterministic and can confuse users. There is no runtime feature check.

## Test/Build Signals
Strong signals include broad compile coverage across arithmetic, memory, extraction, and constructor APIs under `-mavx`; assembly checks for `vzeroupper`/`vzeroall`; and regression tests around inline-function versus macro behavior when optimization is disabled.
