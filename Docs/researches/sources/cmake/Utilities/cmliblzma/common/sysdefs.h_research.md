# Research: sources/cmake/Utilities/cmliblzma/common/sysdefs.h

## Purpose
This header is the foundational portability layer for vendored liblzma code. It centralizes standard includes, integer-format fallback macros, boolean compatibility, compiler compatibility shims, and small convenience macros used throughout the library.

## Important APIs/Data Structures
- Includes generated `config.h`, then standard headers conditioned on `HAVE_*` macros.
- Integer and format fallbacks:
  - `UINT32_C`, `UINT32_MAX`, `PRIu32`, `PRIx32`, `PRIX32`
  - `UINT64_C`, `UINT64_MAX`, `PRIu64`, `PRIx64`, `PRIX64`
  - `SIZE_MAX` derivation from `SIZEOF_SIZE_T`
- Boolean compatibility: defines `bool`, `true`, `false`, and `_Bool` fallback when `<stdbool.h>` is unavailable.
- Compiler portability shims:
  - `inline` and `restrict` compatibility for older MSVC/EDG/LCC
  - `lzma_attr_alloc_size(x)` attribute wrapper
- Utility macros:
  - `memzero`
  - `my_min`, `my_max`
  - `ARRAY_SIZE`

## Control Flow
1. The header first applies a few MSVC warning pragmas to tolerate known signature/type mismatches from bundled code.
2. It includes generated `config.h`, then pulls in standard integer/limits headers according to feature macros.
3. It synthesizes missing integer constants and printf-format macros based on assumptions that `int` is 32-bit and `long` is either 32-bit or 64-bit.
4. It corrects known broken `SIZE_MAX` environments and rejects builds where `size_t` is neither 32 nor 64 bits.
5. It provides a bool fallback for pre-C99 systems and then installs compiler-specific `inline`/`restrict` aliases where needed.
6. Finally it defines small helper macros used pervasively in the rest of liblzma.

## Dependencies
- Relies on generated `config.h` for `HAVE_*`, `SIZEOF_SIZE_T`, and related configuration values.
- Assumes downstream code includes this header before relying on the standardized macros and type shims.

## Integration Points
- Included directly by `mythread.h` and indirectly by much of vendored liblzma.
- `tuklib_config.h` can include `sysdefs.h` when `HAVE_CONFIG_H` is set, making this header part of the tuklib portability surface too.
- The generated `config.h` from `CMakeLists.txt` drives most conditional behavior here.

## Risks
- The fallback logic makes explicit assumptions about integer sizes and platform models; genuinely unusual ABIs will fail preprocessing or, worse, compile with incorrect assumptions if the macros are misleading.
- Defining `inline`/`restrict` macros can interact with other headers if include order is unusual.
- Because this header sits at the base of the vendored library, mistakes here cascade broadly.

## Test/Build Signals
- Successful compilation of the full vendored liblzma tree is the strongest signal, since almost every source depends on this header's contracts.
- Configuration tests should ensure `SIZEOF_SIZE_T`, `HAVE_STDBOOL_H`, `HAVE_STDINT_H`, and related macros are populated correctly in generated `config.h`.
- Platform-matrix builds on older MSVC, MinGW, and POSIX compilers are especially valuable because many branches specifically target those environments.
