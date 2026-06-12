# Research: sources/cmake/Utilities/cmzlib/zconf.h

## Purpose

`zconf.h` is zlib's configuration and portability layer. It maps symbol names for vendoring, detects platform/compiler capabilities, defines core public types and calling-convention macros, and establishes large-file, DLL, and 16-bit compatibility behavior that the rest of zlib and its consumers compile against.

## Important APIs and Data Structures

Important compile-time interfaces include symbol-prefix remapping under `Z_PREFIX`, the CMake vendoring hook `#include "cm_zlib_mangle.h"`, portability macros such as `ZEXTERN`, `ZEXPORT`, `ZEXPORTVA`, `FAR`, `OF`, and storage-size knobs `MAX_WBITS` and `MAX_MEM_LEVEL`. Public typedefs like `Byte`, `Bytef`, `uInt`, `uLong`, `voidp`, `voidpf`, `z_size_t`, `z_off_t`, `z_off64_t`, and `z_crc_t` are also defined here.

## Control Flow

The file's logic is entirely compile-time. It first optionally rewrites nearly all exported zlib symbols and typedef names when `Z_PREFIX` is enabled. It then classifies the target platform, derives `STDC`/`STDC99` support, configures 16-bit memory-model behavior, selects DLL import/export and WinAPI calling conventions on Windows, defines base types, and finally computes large-file and offset typedef behavior based on `_LARGEFILE64_SOURCE`, `_FILE_OFFSET_BITS`, and related feature macros.

## Dependencies

`zconf.h` includes `cm_zlib_mangle.h`, and conditionally includes standard headers such as `<stddef.h>`, `<sys/types.h>`, `<stdarg.h>`, `<unistd.h>`, and `<windows.h>`. Many other zlib headers, especially `zlib.h`, depend on the typedefs and macros established here.

## Integration Points

This header is the foundational public ABI layer for vendored zlib in CMake. `zlib.h` includes it first, third-party users indirectly consume its typedefs, and zlib implementation files compile different code paths based on macros originating here, such as `SYS16BIT`, `ZLIB_DLL`, `ZLIB_WINAPI`, `Z_SOLO`, `Z_LARGE64`, and `Z_WANT64`.

## Risks

Small macro changes here can alter ABI, symbol names, calling conventions, or file-offset sizes across the whole library. The prefix-remapping block is especially sensitive because a missing remap can reintroduce symbol collisions with a system zlib, while an incorrect one can break internal linkage or init macros. Legacy platform support also increases maintenance risk because many branches are difficult to exercise on modern CI.

## Test/Build Signals

The strongest signals are successful multi-platform builds, correct symbol isolation through `cm_zlib_mangle.h`/`Z_PREFIX`, and passing large-file, DLL, and wide-path tests where applicable. Compiler warnings about type-size or calling-convention mismatches are especially meaningful here because they usually point to real configuration drift rather than local implementation bugs.
