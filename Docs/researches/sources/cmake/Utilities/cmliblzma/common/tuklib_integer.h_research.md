# Research: sources/cmake/Utilities/cmliblzma/common/tuklib_integer.h

## Purpose
This header centralizes low-level integer portability helpers for liblzma. It normalizes byte swapping, endian conversion, aligned and unaligned integer access, and 32-bit bit-scan primitives across compilers and CPU families. It exists to let compression and checksum code read and write binary formats efficiently without duplicating architecture-specific logic.

## Important APIs/data structures
The file is macro- and inline-function-heavy rather than type-heavy. Key families are `byteswap16/32/64`, `conv16/32/64be`, `conv16/32/64le`, unaligned accessors like `read32le` and `write64be`, aligned accessors like `aligned_read64le`, and scan helpers `bsr32`, `clz32`, `ctz32`, and alias `bsf32`.

## Control flow
Compile-time feature detection drives almost everything. The header first chooses byte-swap backends from compiler builtins or system headers, then derives endian-conversion macros from `WORDS_BIGENDIAN`. It next selects safe implementations for unaligned and aligned loads/stores, preferring `memcpy` for standards compliance and switching to direct type punning only when configured. Bit-scan helpers branch by compiler intrinsics or inline assembly availability.

## Dependencies
Direct includes are `tuklib_common.h`, `<string.h>`, and later `<stdint.h>`. Many paths depend on configuration macros such as `TUKLIB_FAST_UNALIGNED_ACCESS`, `TUKLIB_USE_UNSAFE_TYPE_PUNNING`, `WORDS_BIGENDIAN`, and builtin-detection macros.

## Integration points
`check.c` and `crc32_arm64.h` rely on endian conversion and aligned read helpers. The `.xz` API layer indirectly depends on this header through internal code that must decode headers, checks, and integer fields consistently on all targets.

## Risks
This header trades portability against speed. Mis-set compile-time macros can produce undefined behavior, especially around aliasing or alignment. Endianness mistakes here would cascade into checksum mismatches and broken on-disk format parsing.

## Test/build signals
The large amount of `#if` gating is the main build signal: this file must compile across many compiler/OS combinations. Runtime-sensitive areas are the aligned/unaligned access paths and bit-scan fallbacks; cross-architecture tests are especially important because most logic is resolved at compile time.
