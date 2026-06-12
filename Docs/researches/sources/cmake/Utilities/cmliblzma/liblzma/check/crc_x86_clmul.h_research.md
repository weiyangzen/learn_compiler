# Research: sources/cmake/Utilities/cmliblzma/liblzma/check/crc_x86_clmul.h

## Purpose
Implements the x86/CLMUL accelerated CRC32 and CRC64 backends, plus CPU feature detection needed when those backends are built alongside generic fallbacks.

## Important APIs/Data Structures
- `crc_simd_body(...)` is the shared SIMD folding core.
- `crc32_arch_optimized(...)` and `crc64_arch_optimized(...)` are backend entry points selected by the including file.
- `is_arch_extension_supported()` checks CPUID for CLMUL, SSSE3, and SSE4.1.
- Uses `__m128i` state vectors and target-specific function attributes.

## Control Flow
The shared SIMD body aligns the input virtually, constructs shuffle masks, folds full vectors with carry-less multiplication, and handles small or unaligned buffers. The CRC32 and CRC64 wrappers then perform the reduction from folded SIMD state into final scalar CRC values. When generic code is present, `is_arch_extension_supported()` supports runtime dispatch.

## Dependencies
Depends on `immintrin.h`, optional CPUID headers, and macros from `crc_common.h`/`common.h`. It is included, not compiled directly, and expects `BUILDING_CRC32_CLMUL` or `BUILDING_CRC64_CLMUL`.

## Integration Points
This header is pulled into `crc32_fast.c` or `crc64_fast.c` to materialize the optimized backend within the caller’s translation unit.

## Risks
Vector math, alignment masking, and final polynomial reductions are correctness-critical and highly compiler-sensitive. The file already carries a targeted MSVC x86 workaround for bad optimized code generation in the CRC64 path.

## Test/Build Signals
Build behavior depends on compiler target attributes, `CRC_USE_GENERIC_FOR_SMALL_INPUTS`, CPUID availability, ISA macros, and platform/compiler-specific intrinsics support.
