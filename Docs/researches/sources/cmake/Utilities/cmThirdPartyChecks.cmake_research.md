# Research: sources/cmake/Utilities/cmThirdPartyChecks.cmake

## Purpose
This CMake fragment hard-codes third-party feature-detection results for bundled dependencies instead of running many `try_compile`/probe checks at configure time. Its job is to provide a stable capability matrix for supported targets, especially Windows, where vendored projects like libarchive, curl, and expat expect a large set of `HAVE_*`, size, crypto, and type macros.

## Important APIs/Data Structures
- The entire file is a declarative key-value table built from `set(...)` assignments such as `HAVE_ASSERT_H`, `HAVE_STRTOK_R`, `SIZEOF_CURL_SOCKET_T`, and `ARCHIVE_CRYPTO_SHA1_WIN`.
- The first block establishes platform-independent truths shared across supported builds, including basic headers, `memmove`, locale support, and `CMAKE_SIZEOF_UNSIGNED_SHORT` for `TEST_BIG_ENDIAN` consumers.
- A single `if(WIN32)` block overrides or adds Windows-specific feature facts, including POSIX absence markers, Windows header availability, wide-character support, type substitutions (`ID_T`, `GID_T`, `UID_T`), and libarchive crypto backend selections.

## Control Flow
- The file executes linearly with only one major branch: unconditional baseline assignments followed by a Windows-specific overlay inside `if(WIN32)`.
- Within the Windows block, a nested `if(NOT MINGW)` adjusts `HAVE_STRTOK_R`, recognizing that MinGW differs from other Windows toolchains for that probe.
- There are no loops, macros, or computed tables; the intent is to encode known answers explicitly so configure-time probing can be skipped.

## Dependencies
- It depends on the consuming bundled projects using these variable names exactly as if they had been produced by their own feature-detection logic.
- The file’s correctness depends on CMake’s supported-platform policy: the hard-coded values are only safe as long as the project continues targeting the same environment set called out in comments.

## Integration Points
- This fragment integrates with vendored third-party builds under `Utilities/`, especially projects that would otherwise perform many compile or header probes.
- The variable names show concrete cross-library integration: curl socket size/types, expat/libc header assumptions, libarchive crypto backends, and Windows API availability are all encoded in one shared place.

## Risks
- The file trades configure speed and determinism for adaptability; if support expands to a new toolchain or platform variant, hard-coded answers can become wrong silently.
- Large static feature tables are easy to let drift from upstream third-party expectations when vendored versions change their probe names or semantics.
- The Windows-only block is particularly high risk because it encodes many negative POSIX capability assumptions that may not hold uniformly across every Windows environment.

## Test/Build Signals
- The main signal is the absence of downstream configure-time probe failures or miscompiled bundled libraries when these variables are injected.
- Because the file itself has no assertions, validation happens indirectly through successful compilation and runtime behavior of the vendored dependencies that consume the values.
