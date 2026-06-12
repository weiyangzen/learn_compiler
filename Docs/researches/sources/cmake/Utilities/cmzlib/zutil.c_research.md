# Research: sources/cmake/Utilities/cmzlib/zutil.c

## Purpose

`zutil.c` implements low-level utility functions shared across zlib: version reporting, compile-flag introspection, error-string mapping, fallback memory operations when `memcpy` is unavailable, and default allocator/free routines including legacy 16-bit DOS-specific allocation handling.

## Important APIs and Data Structures

Key exports are `zlibVersion()`, `zlibCompileFlags()`, `zError(int)`, and, when not building `Z_SOLO`, `zcalloc()` and `zcfree()`. The `z_errmsg` table is the canonical mapping from zlib status codes to user-facing strings. Under `ZLIB_DEBUG`, the file also defines `z_verbose` and `z_error()`. For 16-bit Turbo C builds it uses a local `ptr_table` to remember normalized far pointers that must be restored before freeing.

## Control Flow

The file begins by defining the static error-string table and trivial version/error accessors. `zlibCompileFlags()` builds a bitfield describing type sizes and compile-time features such as debug, WinAPI, fixed tables, dynamic CRC tables, gzip support, and `snprintf` availability. If `HAVE_MEMCPY` is absent, `zmemcpy()`, `zmemcmp()`, and `zmemzero()` provide bytewise fallbacks. The allocator section then selects among several compile-time branches: Turbo C 16-bit normalized `farmalloc`, Microsoft 16-bit `_halloc`, or ordinary `malloc`/`calloc`/`free` for normal hosts.

## Dependencies

The file includes `zutil.h` and, unless `Z_SOLO` is set, `gzguts.h`. It depends on standard C library allocation APIs and on many platform/compiler macros established by `zconf.h` and `zutil.h`.

## Integration Points

This is shared support code for most of zlib. The public API surfaces `zlibVersion()`, `zlibCompileFlags()`, and `zError()` directly, while deflate/inflate initialization paths fall back to `zcalloc()`/`zcfree()` when callers leave custom allocators null. The `z_errmsg` table is also consumed through `ERR_MSG()` in `zutil.h`.

## Risks

The allocator branches are highly platform-specific and mostly relevant to legacy targets, which makes them easy to neglect and hard to validate. `zlibCompileFlags()` is effectively part of externally observable behavior, so feature-bit mistakes can mislead diagnostics. The manual memory-operation fallbacks are simple but performance-poor and must remain byte-accurate.

## Test/Build Signals

Useful signals are correct `zlibVersion()`/`zlibCompileFlags()` outputs, accurate error-string mapping for all documented status codes, and successful default-allocation behavior in deflate/inflate initialization. Legacy 16-bit paths are unlikely to be covered in normal CI, so modern build coverage mainly validates the common allocator and fallback-memory-operation branches.
