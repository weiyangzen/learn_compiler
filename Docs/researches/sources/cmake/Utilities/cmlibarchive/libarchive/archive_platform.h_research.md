# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_platform.h

## Purpose
Centralizes platform configuration, feature-test fallout, portability shims, and internal build macros for libarchive source files.

## Important APIs/data structures
- Defines `__LIBARCHIVE_BUILD` and includes either a generated `config.h` or a manually supplied `PLATFORM_CONFIG_H`.
- Handles Apple deployment-target adjustments for `HAVE_FUTIMENS` and `HAVE_UTIMENSAT`.
- Pulls in Windows support via `archive_windows.h` and defines `__LA_LIBC_CC` for callback calling conventions.
- Provides fallback integer limits and `PRIx32`/`PRId32` format macros.
- Defines `CAN_RESTORE_METADATA_FD`, internal errno defaults like `ARCHIVE_ERRNO_FILE_FORMAT`, and `__LA_FALLTHROUGH`.
- On non-Windows builds, aliases `la_stat` to `stat`.

## Control flow
Every libarchive source file includes this header first. Compile-time branches select configuration sources, patch known libc issues, import Windows support types for Cygwin/Win32, and fill in missing constants or macros when the platform headers do not provide them. There is no runtime behavior beyond the macros it injects into other translation units.

## Dependencies
- Generated or hand-built configuration headers.
- Optional OS headers such as `AvailabilityMacros.h`, `windef.h`, and `archive_windows.h`.
- Standard integer headers when available.

## Integration points
This file is the root portability layer for the whole libarchive subset. Downstream files rely on it for feature macros, error-code defaults, integer-format definitions, and Windows/POSIX abstraction glue.

## Risks
Because it sits at the base of nearly every translation unit, small macro changes can ripple through the entire build. The file mixes configuration, ABI calling-convention rules, and fallback constant definitions, so accidental include-order or config mismatches are high-impact. Platform-specific workarounds can become stale as toolchains evolve.

## Test/build signals
The strongest signal is broad successful compilation across target platforms. Specific build coverage should include macOS deployment-target variants, Windows with and without Cygwin, old glibc configurations, and environments lacking some integer limit or printf-format macros.

