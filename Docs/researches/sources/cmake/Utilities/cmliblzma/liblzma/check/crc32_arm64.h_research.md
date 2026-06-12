# Research: sources/cmake/Utilities/cmliblzma/liblzma/check/crc32_arm64.h

## Purpose
This internal header provides an ARM64-optimized CRC32 implementation and, when both generic and optimized CRC paths are built, a runtime probe for whether the CPU exposes the needed CRC32 instructions.

## Important APIs/data structures
The main implementation is `crc32_arch_optimized(const uint8_t *buf, size_t size, uint32_t crc)`. The runtime capability helper is `is_arch_extension_supported()`. The `crc_attr_target` macro applies a compiler target attribute for CRC instructions when supported by the compiler front end.

## Control flow
`crc32_arch_optimized` inverts the incoming CRC, aligns the buffer to 8-byte boundaries, processes leading bytes with `__crc32b`, the aligned bulk with `__crc32d(aligned_read64le(...))`, then tail bytes with `__crc32b`, and inverts the CRC again before returning. If both generic and optimized implementations coexist, `is_arch_extension_supported` dispatches through OS-specific CPU feature probes such as `getauxval`, `elf_aux_info`, `IsProcessorFeaturePresent`, or `sysctlbyname`.

## Dependencies
This file depends on ARM CRC intrinsics from `<arm_acle.h>` unless building with MSVC ARM64, the aligned integer helper `aligned_read64le`, and configuration macros like `CRC32_GENERIC`, `CRC32_ARCH_OPTIMIZED`, and the platform feature-detection macros.

## Integration points
It plugs into liblzma’s CRC32 backend selection and depends on the integer portability layer in `tuklib_integer.h`. The runtime probe is only relevant when a generic fallback is also present.

## Risks
This file is highly architecture- and toolchain-sensitive. Wrong target attributes or missing runtime probes can produce illegal-instruction crashes or leave performance on the table. The alignment optimization also assumes the supporting helper behaves correctly on ARM64.

## Test/build signals
Signals include successful compilation on GCC/Clang/MSVC ARM64 variants, correct fallback when runtime support is absent, and CRC equivalence between optimized and generic implementations across aligned and unaligned buffers.
