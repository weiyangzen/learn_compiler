# Research: sources/gcc/gcc/config/i386/avx2intrin.h

## Purpose
This header is GCC’s main AVX2 intrinsic facade. It exposes the Intel-style `_mm*` and `_mm256*` APIs for 256-bit integer SIMD operations, plus several related 128-bit helpers that AVX2 extends or introduces. The file is the public translation layer between user-facing intrinsic names and GCC’s internal x86 builtins or vector operators.

## Important APIs/Data Structures
- The dominant public types are `__m128i` and `__m256i`, with additional use of `__m128`, `__m256`, `__m128d`, and `__m256d` for gather and broadcast helpers.
- API families include:
- integer arithmetic and saturation: `_mm256_add*`, `_mm256_sub*`, `_mm256_abs*`, `_mm256_mul*`, `_mm256_avg*`, `_mm256_madd*`
- packing, unpacking, compare, min/max, sign, shuffle, blend, and permute operations
- byte-lane alignment and shifts, including both immediate and variable-count forms
- broadcasts, insert/extract helpers, and 128-bit lane permutation helpers
- masked loads/stores and gather loads for integer, single-precision, and double-precision element types
- horizontal reduction helpers near the end of the file for 8-bit and 16-bit lanes
- Implementation techniques vary:
- straightforward vector expressions are used for simple elementwise ops like add, compare, bitwise `and`, and `xor`
- direct `__builtin_ia32_*` calls are used where hardware semantics are more specialized
- macros are used for immediate-sensitive operations such as `_mm256_alignr_epi8`, `_mm256_shuffle_epi32`, gather forms, and some reduction scaffolding
- reduction helpers are built from internal macros like `_MM_REDUCE_OPERATOR_BASIC_EPI16`, `_MM_REDUCE_OPERATOR_MAX_MIN_EP16`, and their 256-bit / 8-bit counterparts

## Control Flow
The header starts with include and target guards, enabling `avx2` temporarily when needed. Individual intrinsics then lower through one of three patterns:
1. Pure vector-operator wrappers for operations GCC can express directly with vector arithmetic or comparisons.
2. Inline wrappers around a single x86 builtin for instructions with dedicated backend support.
3. Macro wrappers when the instruction requires immediate operands or when optimized and non-optimized builds need different code shapes to keep pattern matching valid.

The gather section is a notable control-flow cluster. It defines function-style inline wrappers first, then macro aliases that inject zero sources or preserve immediate scale arguments in a backend-friendly form. The reduction section builds scalar results by repeatedly applying shuffles and existing `_mm`/`_mm256` operations through helper macros rather than through dedicated backend instructions.

## Dependencies
- Must be included through `<immintrin.h>`.
- Depends on GCC vector extensions, GCC x86 builtins, and the backend’s AVX2 instruction patterns.
- Reuses foundational helpers and types from earlier SSE/AVX headers, such as undefined-value constructors, zero constructors, broadcast helpers, and preexisting 128-bit intrinsics.
- Uses `__OPTIMIZE__` to choose between inline-function and macro forms for some immediates, so behavior is partly conditioned by the compiler’s optimization mode.

## Integration Points
This file is one of the central integration points for x86 SIMD code in GCC. Frontend user code sees standard intrinsic names; this header maps them to internal vector types and builtins; instruction selection in the backend recognizes the builtins or vector patterns and emits AVX2 instructions. It also bridges older SSE-width APIs with AVX2-width forms by providing 128-bit helpers alongside 256-bit operations, which lets later headers build on a consistent naming and lowering scheme.

## Risks
- The file mixes inline functions, macros, pure vector expressions, and builtin calls. That variety increases maintenance risk because semantic changes in one style may not automatically propagate to the others.
- Immediate-sensitive operations are fragile. If a macro becomes an inline function or if constant folding changes, GCC may stop matching the intended instruction pattern.
- Gather intrinsics are especially error-prone because they involve element size, index width, passthrough source vectors, and scale-immediate constraints.
- The reduction helpers are library-side compositions rather than single instructions, so subtle shuffle bugs or signedness mistakes could produce scalar misreductions without obvious backend errors.
- Because the file is large and long-lived, new additions can accidentally rely on helpers defined later or duplicate older APIs with slightly different semantics.

## Test/Build Signals
- Build constraints are explicit: direct inclusion is rejected, and non-AVX2 translation units temporarily push `#pragma GCC target("avx2")`.
- The presence of `__OPTIMIZE__` branches is a strong signal that both optimized and unoptimized builds matter and should be tested.
- The gather, immediate-shuffle, and reduction macro sections are the highest-value compilation tests because they are most sensitive to instruction-pattern matching.
- The file closes with `#pragma GCC pop_options`, confirming that local target enabling is intended to be self-contained and testable in mixed-feature builds.
