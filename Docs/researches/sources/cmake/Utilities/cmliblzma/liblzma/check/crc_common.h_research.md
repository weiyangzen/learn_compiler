# Research: sources/cmake/Utilities/cmliblzma/liblzma/check/crc_common.h

## Purpose
Centralizes CRC helper macros and build-time feature selection for CRC32 and CRC64 implementations.

## Important APIs/Data Structures
- Byte extraction macros `A/B/C/D` and shift macros `S8/S32`.
- Sanitizer opt-out macro `crc_attr_no_sanitize_address`.
- Feature-selection macros such as `CRC32_GENERIC`, `CRC64_ARCH_OPTIMIZED`, `CRC_X86_CLMUL`, `CRC32_ARM64`, and `CRC_USE_GENERIC_FOR_SMALL_INPUTS`.

## Control Flow
There is no runtime control flow. The header uses layered preprocessor checks to decide which generic and optimized implementations get compiled, and whether runtime detection is required.

## Dependencies
Depends on `common.h` for platform/compiler macros and integer helpers. It must stay in sync with table emission rules in `crc32_table.c` and `crc64_table.c`.

## Integration Points
Included by the fast CRC source files and indirectly shapes which symbols, tables, and backend headers are compiled into the library.

## Risks
This header is effectively a configuration matrix. Divergence between its feature predicates and those used elsewhere can produce missing tables, dead code, or wrong runtime dispatch combinations.

## Test/Build Signals
Strong build signals include `HAVE_ARM64_CRC32`, `HAVE_USABLE_CLMUL`, `__PCLMUL__`, `WORDS_BIGENDIAN`, runtime-detection platform macros, and constructor/sanitizer attribute support.
