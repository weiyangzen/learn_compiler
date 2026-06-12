# Research: sources/cmake/Utilities/cmexpat/ConfigureChecks.cmake

## Purpose
This configure script probes the host C environment so the vendored Expat build can emit a tailored `expat_config.h`. It centralizes header checks, symbol checks, endianness detection, and entropy-source capability detection.

## Important APIs/data structures
- Imported CMake modules:
  - `CheckCCompilerFlag`
  - `CheckCSourceCompiles`
  - `CheckIncludeFile`
  - `CheckIncludeFiles`
  - `CheckLibraryExists`
  - `CheckSymbolExists`
  - `TestBigEndian`
- Generated cache/result variables:
  - `HAVE_*` header and symbol booleans
  - `STDC_HEADERS`
  - `WORDS_BIGENDIAN`
  - `BYTEORDER`
  - `HAVE_SYSCALL_GETRANDOM`
- Optional `EXPAT_WITH_LIBBSD` handling that temporarily binds `CMAKE_REQUIRED_LIBRARIES` and prefixes include probes with `bsd/`.

## Control flow
- Loads check modules.
- Probes common headers one by one with `check_include_file`.
- Probes libc/system functions with `check_symbol_exists`.
- If `EXPAT_WITH_LIBBSD` is enabled, switches probe context to `-lbsd` and `bsd/stdlib.h` for `arc4random*`.
- Falls back from `arc4random_buf` to `arc4random`.
- Runs `check_include_files` to derive `STDC_HEADERS`.
- Runs `test_big_endian`, then normalizes result into numeric `BYTEORDER` values `4321` or `1234`.
- Compiles a small `_GNU_SOURCE` test program to check whether raw `syscall(SYS_getrandom, ...)` is available.

## Dependencies
- Depends on CMake's standard configure-check modules.
- Consumes optional variables `EXPAT_WITH_LIBBSD` and `LIB_BSD`.
- Feeds results into `expat_config.h.cmake`.

## Integration points
- `CMakeLists.txt` includes this file before generating `expat_config.h`.
- The resulting booleans influence entropy gathering, endianness-sensitive code, optional mmap usage, and availability of standard headers inside Expat internals.
- The libbsd branch supports platforms where `arc4random*` exists outside the default libc namespace.

## Risks
- Configure checks reflect the build environment, not necessarily the runtime environment, so cross-compilation can produce mismatches if toolchain metadata is incomplete.
- `_GNU_SOURCE` is injected only for the `syscall` probe; discrepancies between probe flags and final compile flags can create false positives or negatives.
- `CheckLibraryExists` is included but unused here, which may suggest legacy drift or partial refactoring.

## Test/build signals
- Build signal: a successful configure pass populates the `HAVE_*`, `BYTEORDER`, and `WORDS_BIGENDIAN` substitutions consumed by `expat_config.h`.
- Portability signal: failures here usually appear early, before compiling Expat proper.
- Security-related signal: positive results for `getrandom`, `arc4random_buf`, or the syscall fallback determine whether stronger entropy paths are available to the parser.
