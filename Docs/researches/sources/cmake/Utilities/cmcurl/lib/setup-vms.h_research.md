# Research: sources/cmake/Utilities/cmcurl/lib/setup-vms.h

## Purpose
This header encapsulates VMS portability shims. It overrides environment/path and passwd handling, normalizes pointer-size and case-sensitivity issues, and remaps large sets of OpenSSL, GSSAPI, Kerberos, and zlib symbols to the uppercase or platform-specific names expected by VMS toolchains and libraries.

## Important APIs/data structures
- Runtime helper shims:
  - `vms_getenv()`
  - `vms_getpwuid()`
  - `vms_translate_path()` on 32-bit DEC C builds
  - cached `static struct passwd vms_passwd_cache`
- Macro remaps:
  - `getenv`, `getpwuid`
  - VMS service names like `sys$assign`
  - Extensive OpenSSL symbol aliases such as `SSL_connect -> SSL_CONNECT`
  - GSSAPI/Kerberos uppercase toggles
  - Optional zlib uppercase names on VAX

## Control flow
Most of the file is compile-time transformation. The few runtime helpers first query DEC C runtime functions, then optionally translate VMS path syntax into Unix-style paths before returning results. `vms_getpwuid()` may copy the returned passwd struct into a static cache if the home directory path needs translation. The remainder is a long list of macro aliases ensuring that later source code can use standard symbol spellings.

## Dependencies
- VMS/DEC C specific headers such as `unixlib.h`
- `stdlib.h`, `pwd.h`, `string.h`
- Optional OpenSSL and zlib headers depending on platform branches
- Pointer-size and compiler feature macros like `__DECC`, `__INITIAL_POINTER_SIZE`, `__VAX`

## Integration points
- Included as part of platform setup so ordinary libcurl sources can call common APIs without littering VMS conditionals everywhere.
- Especially important for SSL, GSSAPI, and filesystem path handling on VMS builds.

## Risks
- The file relies on many compiler and ABI conditionals; pointer-size mistakes would be serious.
- `vms_getpwuid()` uses a static cache, so reentrancy/thread-safety characteristics depend on broader build assumptions.
- Macro alias breadth increases the chance of symbol collisions or confusing diagnostics.

## Test/build signals
- Strong build signals include successful compilation against VMS OpenSSL/GSSAPI images with uppercase symbol expectations.
- Runtime validation should cover environment lookup, translated home directories, and any SSL path-loading logic.
