# Research: sources/cmake/Utilities/cmzstd/lib/common/compiler.h

## Purpose

`compiler.h` is Zstandard's shared compiler/architecture abstraction layer. It defines inline-control macros, branch prediction hints, target attributes, prefetch helpers, SIMD-detection macros, fallthrough annotations, alignment helpers, pointer arithmetic utilities, and sanitizer-poisoning declarations.

## Important APIs and Data Structures

Key macros and helpers include `FORCE_INLINE_TEMPLATE`, `HINT_INLINE`, `MEM_STATIC`, `FORCE_NOINLINE`, `TARGET_ATTRIBUTE`, `BMI2_TARGET_ATTRIBUTE`, `PREFETCH_L1`, `PREFETCH_L2`, `PREFETCH_AREA`, `LIKELY`, `UNLIKELY`, `ZSTD_UNREACHABLE`, `ZSTD_FALLTHROUGH`, `ZSTD_ALIGNOF`, `ZSTD_ALIGNED`, `ZSTD_isPower2(size_t)`, and `ZSTD_maybeNullPtrAdd(unsigned char*, ptrdiff_t)`. It also declares ASan/MSan poisoning interfaces when those sanitizers are enabled.

## Control Flow

The file is dominated by compile-time feature selection. It first chooses inline and calling-convention annotations per compiler, then defines optional prefetch and no-vectorize behavior, branch-prediction macros, SIMD availability macros, attribute wrappers, alignment helpers, and finally sanitizer-specific declarations. The only runtime helpers are tiny inline functions such as `ZSTD_isPower2()` and `ZSTD_maybeNullPtrAdd()`.

## Dependencies

It includes `<stddef.h>` and `portability_macros.h`, and conditionally pulls in intrinsic headers such as `<mmintrin.h>`, `<intrin.h>`, `<immintrin.h>`, `<emmintrin.h>`, and `<arm_neon.h>`. Many branches depend on compiler-defined feature macros and sanitizer feature flags.

## Integration Points

Nearly every Zstandard common header or source file depends on this layer, directly or indirectly. `entropy_common.c` uses `BMI2_TARGET_ATTRIBUTE`, `bitstream.h` uses branch hints and fallthrough support, and other components rely on `MEM_STATIC`, `PREFETCH_*`, and SIMD feature macros to shape performance-sensitive code generation.

## Risks

This file centralizes many portability assumptions, so a bad change can cause widespread compile failures or subtler codegen regressions. The sanitizer-poisoning declarations and architecture-specific includes are especially sensitive because they vary by toolchain and platform. There is also a performance-risk dimension: incorrect hints or target attributes may not break correctness but can significantly alter generated code.

## Test/Build Signals

The main signals are broad compiler-matrix builds, sanitizer-enabled builds, and architecture-specific configurations that exercise x86, ARM, and generic fallback branches. Performance benchmarks are also relevant here because many changes affect inlining, vectorization, prefetching, and dispatch decisions rather than functional behavior alone.
